# Deployment Overview
* Server is running at: [[http://52.8.24.90/|http://52.8.24.90/]], or [http://gracehopper.org/sponsor-registration-codes/](http://gracehopper.org/sponsor-registration-codes/).
* Server [[Installation Instructions|Installation Instructions]].

== Server Deployment Details ==

The entire environment is run in a Python virtual environment.  The [`regonline_integration/requirements.txt`](../blob/sf-integration/requirements.txt) file spells out the needed modules.  [`regonline_integration/Makefile`](../blob/sf-integration/Makefile)details some of the software dependencies and installation steps necessary to set up this on a new server.

The [`present.py`](../blob/sf-integration/present.py) and [`dataserver.py`](../blob/sf-integration/dataserver.py) web services are standalone Python web servers, which are reverse proxied by Nginx.  The [`reg-online-export.py`](../blob/sf-integration/reg-online-export.py) data synchronization process is a standalone Python script, set to run in a loop with a 15 minute sleep between iterations.

Nginx runs under it's default Ubuntu startup scripts.

The other processes are managed by supervisord, the configuration of which is at [`/home/mhayward/regonline_integration/config/supervisord.conf`](../blob/sf-integration/config/supervisord.conf) and the startup script of which is [`/etc/init.d/supervisor`](../blob/sf-integration/deployment/supervisor).

On the server, software is installed in:
* [`/home/matt/regonline_integration`](../tree/sf-integration/) - root of sf-integration branch of this code base
** Configuration is in the [`config/`](../blob/sf-integration/config/) subdirectory
** Persistent data is in the 'datastore/` subdirectory
* [`dataserver.py`](../blob/sf-integration/dataserver.py) runs on internal port 5000
* [`present.py`](../blob/sf-integration/present.py) runs on internal port 5001
* `/etc/init.d/nginx` - default ubuntu startup script for nginx that refers external web traffic to `present.py`, which interacts with `dataserver.py`

Log files are located in `/tmp/*supervisor*`.  Log messages are also sent via syslog to Loggly under Matt's VIBLIO account, where some email alerts are configured.

Mandrillapp is used as the email sending service, under Matt's account.

Credential files are not stored in source control, contact Matt if you need to know about them.

