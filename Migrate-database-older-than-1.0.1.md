We added timezone support in [1.0.1](https://github.com/PassiveDNS/PassiveDNS/releases/tag/1.0.1).

The domain and resolutions added into the database should be wrongly formatted, if you updated your installation.

Here's below a script to run, to update the database records. It will add a timezone field to the timestamps already stored.

```python
from arango import ArangoClient
from dateutil import tz
from datetime import datetime

# ========== replace those values =========
DB_HOST="http://localhost:8529"
DB_USERNAME="root"
DB_PASSWORD="root"
DB_NAME="passive_dns"
TIMEZONE="Europe/Paris"
# =========================================

cl = ArangoClient(DB_HOST)
db = cl.db(DB_NAME, DB_USERNAME, DB_PASSWORD)

tzinfo = tz.gettz(TIMEZONE)


def update_record(record, fields):
    for f in fields:
        d = datetime.fromisoformat(record[f])
        d_new = datetime(d.year, d.month, d.day, d.hour, d.minute, d.second, d.microsecond, tzinfo=tzinfo)
        record[f] = d_new.isoformat()
    
    return record

def update_collection(collection, fields):
    cursor = db.aql.execute(f"""
        FOR o IN {collection}
            RETURN o
    """)


    res_list = [o for o in cursor]

    for res in res_list:
        res = update_record(res, fields)
        
        db.aql.execute(f"""
            FOR o IN {collection}
                FILTER o._key == @key
                UPDATE o WITH {res} IN {collection}
        """, bind_vars={"key": res['_key']})


print("updating resolutions...")
update_collection("DomainNameResolution", ['last_updated_at', 'first_updated_at'])

print("updating domain names...")
update_collection("DomainName", ['created_at'])

print("updating user pendings...")
update_collection("UsersPending", ["invited_at"])

print("updating user requests...")
update_collection("UsersRequest", ["requested_at"])

print("done")
```
