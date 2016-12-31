This web-server uses the Python Django framework. We recommend version 1.10, which is the version we developed on.
It will be supported until December 2017. Version 1.11 will be an LTS version supported until 2020 but it's not available as of writing so we can't guarantee stability.
> source: https://www.djangoproject.com/download/

Although Django includes a webserver for development and testing, production should use a more robust server like Apache, via mod_wsgi
> source: https://docs.djangoproject.com/en/1.10/topics/install/#install-apache-and-mod-wsgi

mod_wsgi requires Apache 2.0, 2.2 or 2.4 and Python 3.3+ (We used Apache 2.4 and Python 3.5)

To install:

1. Use your package manager to install `apache2` and make sure the apache user has permission to access your project files:
  1. `chmod 664 ~/myproject/db.sqlite3`
  1. `chmod 775 ~/myproject`
  1. `sudo chown :www-data ~/myproject/db.sqlite3`
  1. `sudo chown :www-data ~/myproject`
1. Use your package manager to install `python3` and `python3-pip`

> source: https://modwsgi.readthedocs.io/en/develop/user-guides/quick-installation-guide.html

mod_wsgi has security issues prior to version 3.4, so as of writing version 3.5+ should be used.

To install:

1. The documentation [suggests compiling from source](https://modwsgi.readthedocs.io/en/develop/user-guides/quick-installation-guide.html) to ensure you have a recent version. On my Ubuntu Mate the package `libapache2-mod-wsgi-py3` is quite recent so I just installed that

1. Follow the [rest of the instructions](https://docs.djangoproject.com/en/1.10/howto/deployment/wsgi/modwsgi/) on the django documentation. (**quick time-saver**: `httpd.conf` doesn't exist on all distributions, see [here](https://wiki.apache.org/httpd/DistrosDefaultLayout) to find out where it is on your distro. For Debian/Ubuntu, you want `/etc/apache2/sites-available/000-default.conf`)

> source: https://modwsgi.readthedocs.io/en/develop/security-issues.html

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

### Troubleshooting
- Make sure the project works with `python3 manage.py runserver` first
- Read the Django guide again :)
- Make sure that the apache user (www-data) can access the project files and the wsgi.py in your project folder
- To ensure that your configuration file has the correct syntax, run `sudo apache2ctl configtest`
- If the server responds but you have an error from Apache, check the logs: `/var/log/apache2/error.log`
- Have you restarted Apache? `sudo systemctl restart apache2`