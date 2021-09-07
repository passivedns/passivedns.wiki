We added timezone support in [1.0.1](https://github.com/PassiveDNS/PassiveDNS/releases/tag/1.0.1).

The domain and resolutions added into the database should be wrongly formatted, if you updated your installation.

Here's below a script to run, to update the database records. It will add a timezone field to the timestamps already stored.
