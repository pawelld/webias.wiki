## Requirements
WeBIAS requires:
 * Python(>=2.6)
 * [CherryPy](http://www.cherrypy.org) (>=3.6)
 * [SQLAlchemy](http://www.sqlalchemy.org) (>=0.9)
 * WebHelpers (>=1.3)
 * [Genshi](http://genshi.edgewall.org) (>=0.7)
 * [MySQLdb](http://sourceforge.net/projects/mysql-python) (>=1.3)
 * MySQL server
 * importlib (built into Python from version 2.7)

## Installation

### Download and unpack the current version of WeBIAS
WeBIAS comes with a setuptools based install script. To install just run:
```
python ./setup.py install
``` 

Alternatively WeBIAS can be downloaded from the PyPI repository e.g. using `easy-install`:
```
easy-install webias
```

### Create a MySQL database and a user with all necessary privileges
You may use a text console mysql client. On your MySQL server run (as root):
```
mysql -p
```
After logging in create a database, user and assign proper privileges and password:
```
mysql> CREATE DATABASE WeBIAS; 
Query OK, 1 row affected (0.78 sec) 

mysql> CREATE USER WeBIAS@localhost; 
Query OK, 0 rows affected (0.00 sec) 

mysql> GRANT ALL PRIVILEGES ON WeBIAS.* TO WeBIAS@localhost; 
Query OK, 0 rows affected (0.01 sec) 

mysql> SET PASSWORD FOR WeBIAS@localhost = PASSWORD('XXX'); 
Query OK, 0 rows affected (0.00 sec)
```
In order to check out created credentials try logging into MySQL server as a new user:
```
mysql -u WeBIAS -D WeBIAS -p
```

## Configuration
Create a directory for server configuration and local files. It can be done by running:
```
$ webias-createdir [--withexamples] /var/webias/my_server
```

The `--withexamples` option installs sample application definitions.

Adjust the configuratiom file (`conf/config.ini`). It is divided into several sections.

### `[Database]` - Database connection
URL given in `db_url` has to conform to the SQLAlchemy syntax for URL of database resources (see [documentation](http://docs.sqlalchemy.org/en/rel_0_7/core/engines.html?highlight=url#database-urls)). WeBIAS has been developed and tested with MySQL, but any database supported by SQLAlchemy can, in principle, be used. For convenience `db_url` is by default set to a template populated by values given in:
* `db_login` - username of a database user
* `db_password` - password of a database user
* `db_host` - host running a database server
* `db_name` - name of a database

### `[Mail]` - E-mail address and account
You have to provide name and e-mail address of the person responsible for the service (`admin_name` and `admin_email`). These will be shown in page footer. E-mail address will be obfuscated to avoid harvesting by bots.

WeBIAS has to send e-mails to users. Therefore, you have to provide access to the SMTP server:

* `smtp_host` - hostname of the SMTP server
* `smtp_login` - username for the STMP server (if required)
* `smtp_pasword` - password for the STMP server (if required)
* `smtp_mail_from` - sender address for outgoing mails

### `[Server]` - Configuration of the web server front end

#### Server details
You have to set the name of your server as well as its server. 

| *Variable name* | *Explanation* |
|---|---|
| `name` | Name which will be included in page titles and other places |
| `root` | Path where the root page will be served |
| `server_url` | URL of the server including `root` |
| `css_url` | URL of the main CSS file (there are some other CSS files, but the main one should contain all themable settings). |

Please note that `root` and `server_url` enable almost any conceivable proxy configuration. `server_url ` is the address of the main page as seen from outside, while `root ` contains the portion of the path, which should be processed be WeBIAS.

#### Exposed ports and SSL
WeBIAS may be deployed in two modes:

##### Behind a proxy
Each solution has its pros and cons. If you want to embed WeBIAS in the larger structure (e.g. serve it as one of the many URLs in a domain) you should redirect HTTP request from the server for the domain to WeBIAS. If you use Apache, you should configure mod_proxy to forward requests to WeBIAS, e.g.:
```
ProxyPass /WeBIAS_dir http://webias_host:port/WeBIAS_dir
ProxyPassReverse /WeBIAS_dir http://webias_host:port/WeBIAS_dir
```
Since some areas of the WeBIAS portal are available only through secure connection (HTTPS) you should also configure SSL in your Apache installation, and use mod_headers to add entry to secure requests to allow WeBIAS to recognize, that these connections are in fact secure although internally they are forwarded through HTTP. Add the following to the configuration of the SSL host:
```
<IfModule mod_headers.c>
    RequestHeader unset X-Forwarded-Ssl
    RequestHeader set X-Forwarded-Ssl on
</IfModule>
```
And make sure the header is unset for insecure HTTP connections:
```
<IfModule mod_headers.c>
    RequestHeader unset X-Forwarded-Ssl
</IfModule>
```
If you run WeBIAS behind a proxy you should set `PROXY` to `True` in `config.py`. You should also set `SERVER_PORT` and `SERVER_HOST` (`0.0.0.0` or `localhost` are fine for most installations). There is no need to configure SSL within WeBIAS.

##### Standalone HTTP server
Alternatively you may run WeBIAS as a standalone HTTP/HTTPS server, providing its own SSL layer. In such a case you have to set `SERVER_SSL_PORT` (most likely you will want to use default ports for HTTP and HTTPS: 80 and 443). You also have to provide SSL certificates as well. Variables `SSL_CERT`, `SSL_KEY` and `SSL_CERT_CHAIN` should be set to respective filenames. Finally, `PROXY` variable is set to `False`. Example:
```
PROXY=False
SERVER_PORT=80
SERVER_SSL_PORT=443
SERVER_HOST='0.0.0.0'
SSL_CERT='/var/www/WeBIAS/cert/myhost.crt'
SSL_KEY='/var/www/WeBIAS/cert/myhost.key'
SSL_CERT_CHAIN='/var/www/WeBIAS/cert/ca.crt'
```

*CAUTION:* Current version of CherrPy (3.6) has issues with uploading large files over secure connection.



###  Files and directories
The locations of the following files and directories have to be provided:

| *Variable name* | *Explanation* |
|---|---|
| BIAS_DIR | Location of the WeBIAS server |
| DBCACHE_DIR | Directory where data files downloaded by biodb module will be stored |
| PID_FILE | PID file |
| LOG_ACCESS | Access log |
| LOG_ERROR | Error log |

### MIME types
Whenever WeBIAS is serving a file (static content or result of computation) it may send a proper MIME type based on its extension. `MIME_TYPES` is a dictionary, which can be extended to contain user defined MIME types.

### Administrator password
Before running WeBIAS for the first time, you have to set up an administrator account. To set or change the administrator password run WeBIAS with `--changepw` option:
```
$ webiasd --changepw server_dir
Enter administrator e-mail: admin@example.com
Enter password: 
Re-enter password: 
```

## Testing

### Start WeBIAS
Start WeBIAS with a service script:
```
$ webiasd server_dir
Starting WeBIAS server
[17/Dec/2012:17:20:29] ENGINE Listening for SIGHUP.
[17/Dec/2012:17:20:29] ENGINE Listening for SIGTERM.
[17/Dec/2012:17:20:29] ENGINE Listening for SIGUSR1.
[17/Dec/2012:17:20:29] ENGINE Bus STARTING
[17/Dec/2012:17:20:29] ENGINE Forking once.
[17/Dec/2012:17:20:29] ENGINE Forking twice.
#
```

Alternatively you may run `webiasd` with a `--foreground` flag to prevent daemonization.

### Enable applications
WeBIAS automatically detects application descriptions in the apps directory and pre-loads app definitions. However, each application has to be enabled by the administrator. To to this:
 1. Log into the WeBIAS server as administrator (login: admin).
 2. Go to Administration Panel>Applications.
 3.  Enable applications.

### Schedulers (needs rewrite)

There are two schedulers available. Batch scheduler (`batchsched.py`) executes jobs on the machine it is running on, while Torque scheduler (`torqsched.py`) submits jobs to the Torque/PBS system. Any number of schedulers may be ran concurrently on any servers as long as they have access to the SQL server. Each scheduler has to have a configuration file containing the following settings:

|*Variable name*|*Explanation*|
|---|---|
| `APPS` | Python list containing IDs of applications for which requests will be handled. If left empty all applications will be served. |
| `CMD_FILE` | Name of the file containing a command line of the actual executable to be put in the working directory |
| `ERR_FILE` | Name of the file to which standard error will be redirected |
| `RES_FILE` | Name of the file to which standard output will be redirected |
| `SCHED_ID` | Unique ID |
| `WRK_DIR` | A directory containing temporary job directories |
| `SLOTS` | Maximal number of jobs to be processed concurrently (0 denotes unlimited) |

Filenames should probably be left with their default values unless they conflict with temporary files created by the application.

Only one scheduler with a given ID may be run. If for some reason a scheduler would fail to release its lock, it can be done manually by running a scheduler with the `removelock` command.

You may also setup a cron job checking, if a scheduler is healthy, and restarting it if necessary. The `ensurerunning` command.  

## Source distribution
Since WeBIAS is made available under the [GNU Affero General Public Licence](http://www.gnu.org/licenses/agpl-3.0.html) you are obliged to make the source code of your installation available for download. To make it easier in the most typical cases we have provided a script called `make_dist.sh` which packs all files checked out from the Subversion repository and puts a file `source.zip` in the `media` directory. The link to this file is placed in the page footer.