> Note: there's a troubleshooting section at the end of the page, so if during the process you run into issues, be sure to check it out

# Installing the tech stack for the group and main servers
> By the time you read this, some of the recommended versions might be wrong be sure to check the sources (time of writing: January 2017)

Both the group server and main server are written in Python3 with the Django framework. 


## Python

We used python 3.5 for development.  You can probably use other versions but sone of our dependencies (mod_wsgi and the cryptography library) require Python 3.3+.

#### Install
You can get it [here](https://www.python.org) or use your package manager to install `python3` and `python3-pip`.


## Django

These 2 servers use the Python Django framework. We developed on version 1.10, which will be supported until December 2017. Version 1.11 will be an LTS version supported until 2020 but it's not available as of writing so we can't guarantee stability. When it comes out it's probably the best bet, to make sure you get security fixes for as long as possible.
> source: https://www.djangoproject.com/download/

#### Install
`pip3 install django` (or `pip` instead of `pip3`, in some OS's). Run as admin/sudo if you get a permission error.


## Apache

Although Django includes a webserver for development and testing, production should use a more robust server like Apache, via mod_wsgi.
> source: https://docs.djangoproject.com/en/1.10/topics/install/#install-apache-and-mod-wsgi

mod_wsgi requires Apache 2.0, 2.2 or 2.4 and Python 3.3+. We used Apache 2.4.
> source: https://modwsgi.readthedocs.io/en/develop/user-guides/quick-installation-guide.html

#### Install 
Use your package manager, on Debian/Ubuntu the package is named `apache2`


## mod_wsgi
According to the docs, mod_wsgi has security issues prior to version 3.4, so as of writing version 3.5+ should be used.
> source: https://modwsgi.readthedocs.io/en/develop/security-issues.html


#### Install
The documentation [suggests compiling from source](https://modwsgi.readthedocs.io/en/develop/user-guides/quick-installation-guide.html) to ensure you have a recent version. On my Ubuntu Mate the package `libapache2-mod-wsgi-py3` is quite recent so I just installed that

## Cryptography library

Use pip, like with Django. `pip3 install cryptography`
> source: https://cryptography.io/en/latest/installation/

## Our utils library (common code between the servers and the client)
from the project's root folder run `pip3 install .`

# Configuring the servers (do this for both the group server and main server)

1. Create the database:
  1. `python3 manage.py sqlmigrate main_server_app 0001`
  1. `python3 manage.py migrate`

1. Prepare Django for integration with Apache:
  1. Test the server by running `python3 manage.py runserver`
  1. `python3 manage.py createsuperuser` to create an admin user for you
  1. Open a browser to `127.0.0.1:8000/admin` and add any needed data, like the owner user
  1. `python3 manage.py collectstatic` to create a static files folder

1. Make sure the Apache user group (www-data) has permission to access your project files. Example for the main server:
  1. `chmod 664 ~/confidential-debt-simplification/main_server/db.sqlite3`
  1. `chmod 775 ~/confidential-debt-simplification/main_server`
  1. `sudo chown :www-data ~/confidential-debt-simplification/main_server/db.sqlite3`
  1. `sudo chown :www-data ~/confidential-debt-simplification/main_server`

1. Follow the [rest of the instructions](https://docs.djangoproject.com/en/1.10/howto/deployment/wsgi/modwsgi/) on the django documentation. (**quick time-saver**: `httpd.conf` doesn't exist on all distributions, see [here](https://wiki.apache.org/httpd/DistrosDefaultLayout) to find out where it is on your distro. For Debian/Ubuntu, you want `/etc/apache2/sites-available/000-default.conf`)


At the end my `/etc/apache2/sites-available/000-default.conf` looked like this:

```
<VirtualHost *:80>
        # The ServerName directive sets the request scheme, hostname and port that
        # the server uses to identify itself. This is used when creating
        # redirection URLs. In the context of virtual hosts, the ServerName
        # specifies what hostname must appear in the request's Host: header to
        # match this virtual host. For the default virtual host (this file) this
        # value is not decisive as it is used as a last resort host regardless.
        # However, you must set it for any further virtual host explicitly.
        #ServerName www.example.com

        ServerAdmin webmaster@localhost
        DocumentRoot /var/www/html

        # Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
        # error, crit, alert, emerg.
        # It is also possible to configure the loglevel for particular
        # modules, e.g.
        #LogLevel info ssl:warn

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined

        # For most configuration files from conf-available/, which are
        # enabled or disabled at a global level, it is possible to
        # include a line for only one particular virtual host. For example the
        # following line enables the CGI configuration for this host only
        # after it has been globally disabled with "a2disconf".
        #Include conf-available/serve-cgi-bin.conf
        Alias /static /home/ricardo/confidential-debt-simplification/main_server/static
        <Directory /home/ricardo/confidential-debt-simplification/main_server/static>
                Require all granted
        </Directory>

        WSGIScriptAlias / /home/ricardo/confidential-debt-simplification/main_server/main_server/wsgi.py
        WSGIDaemonProcess example.com python-path=/home/ricardo/confidential-debt-simplification/main_server
        WSGIProcessGroup example.com

        <Directory /home/ricardo/confidential-debt-simplification/main_server/main_server>
                <Files wsgi.py>
                        Require all granted
                </Files>
        </Directory>
</VirtualHost>
# vim: syntax=apache ts=4 sw=4 sts=4 sr noet
```

# Enabling HTTPS on Apache

(TODO: Write this section)
http://stackoverflow.com/a/32815602
http://stackoverflow.com/a/35270808
https://docs.djangoproject.com/en/1.10/topics/security/#ssl-https

# Security concerns
### You **MUST**:
- Change the `secret_key.txt` on each server's folder
- Generate new keys for the servers:
  1. `python3`
  1. `from utils.crypto import rsa`
  1. `priv, pub = rsa.generate_keys()`
  1. `rsa.dump_key(priv, 'server_keys.PEM')`

- Set DEBUG=FALSE on each server's `x_server/settings` file
- Set ALLOWED_HOSTS (see [here](https://docs.djangoproject.com/en/1.8/howto/deployment/checklist/#environment-specific-settings))
- Configure a frequent backup of the database

### You should also:
- Run `python3 manage.py check --deploy` from each server's folder main folder to get security warnings from Django
- Check the [Django deployment checklist](https://docs.djangoproject.com/en/1.8/howto/deployment/checklist/)
- Check Django's [additional security topics](https://docs.djangoproject.com/en/1.10/topics/security/#additional-security-topics)
> source: https://docs.djangoproject.com/en/1.8/howto/deployment/checklist/

# Troubleshooting
- Make sure the server works by running `python3 manage.py runserver` from the server folder first
- Read the Django guide again :)
- Make sure you created the database _on each_ server (`db.sqlite3`)
- Make sure that the apache user (www-data) can access the project files and the wsgi.py in your project folder
- To ensure that your configuration file has the correct syntax, run `sudo apache2ctl configtest`
- If the server responds but you have an error from Apache, check the logs: `/var/log/apache2/error.log`
- Have you restarted Apache? `sudo systemctl restart apache2`