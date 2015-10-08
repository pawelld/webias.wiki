## Requirements
WeBIAS requires:
 * Python(>=2.6)
 * [CherryPy](http://www.cherrypy.org) (>=3.8)
 * [SQLAlchemy](http://www.sqlalchemy.org) (>=0.9)
 * WebHelpers (>=1.3)
 * [Genshi](http://genshi.edgewall.org) (>=0.7)
 * [MySQLdb](http://sourceforge.net/projects/mysql-python) (>=1.3)
 * MySQL server
 * importlib (built into Python from version 2.7)

In order to use bioinformatics fields [BioPython](http://biopython.org) has to be installed.

## Installation

### Download and unpack the current version of WeBIAS
WeBIAS comes with a setuptools based install script. To install just run:
```
python ./setup.py install
``` 

Alternatively WeBIAS can be downloaded from the PyPI repository e.g. using `easy-install`:
```
easy_install webias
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

Adjust the configuration file (`conf/config.ini`). It is divided into several sections.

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

The server will start even if these options are not set. However sending e-mails will fail without any notification to users. Unsent messages will be logged in error log.

### `[Server]` - Configuration of the web server front end

#### Server details
You have to set the name of your server as well as its server. 

| *Variable name* | *Explanation* |
|---|---|
| `name` | Name which will be included in page titles and other places |
| `root` | Path where the root page will be served. Should begin with `/`. |
| `server_url` | URL of the server including `root`. Should start with `http://`. |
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
If you run WeBIAS behind a proxy you should set `proxy` to `True`. You should also set `server_host` and `server_port` (`0.0.0.0` or `localhost` are fine for most installations). There is no need to configure SSL within WeBIAS.

##### Standalone HTTP server
Alternatively you may run WeBIAS as a standalone HTTP/HTTPS server, providing its own SSL layer. In such a case you have to set `server_ssl_port` (most likely you will want to use default ports for HTTP and HTTPS: 80 and 443). You also have to provide SSL certificates as well. Variables `ssl_cert`, `ssl_key` and `ssl_cert_chain` should be set to respective filenames. Finally, `proxy` variable is set to `False`. Example:
```
proxy = False
server_port = 80
server_ssl_port = 443
server_host = '0.0.0.0'
ssl_cert = '/var/WeBIAS/cert/myhost.crt'
ssl_key = '/var/WeBIAS/cert/myhost.key'
ssl_cert_chain = '/var/WeBIAS/cert/ca.crt'
```

####  Files and directories
The locations of the following files and directories can be set:

| *Variable name* | *Explanation* |
|---|---|
| `pid_file` | location of a PID file |
| `access_log` | access log |
| `error_log` | error log |

WeBIAS will work without filenames for logs. `pid_file` has a reasonable preset in default `config.ini`.


#### MIME types
Whenever WeBIAS is serving a file (static content or result of computation) it may send a proper MIME type based on its extension. `mime_types` is a dictionary, which can be extended to contain user defined MIME types.

### [Scheduler] - Configuration of a computational backend

There are three schedulers available. Batch scheduler (`batch`) executes jobs on the machine it is running on, while Torque (`torque`) and SLURM (`slurm`) schedulers submit jobs to respective job queuing systems. Any number of schedulers may be ran concurrently on any servers as long as they have access to the SQL database. Each scheduler may have a separate section in the `config.ini` file. They are distinguished by the scheduler ID in the section heading (e.g. `[Scheduler:sched_name]`). A section without an ID is used by default. The following settings are available:

|*Variable name*|*Explanation*|
|---|---|
| `type` | Scheduler type (`batch`, `slurm` or `torque`) |
| `sched_id` | Id of a scheduler (allowed only in the section for a default scheduler |
| `cmd_file` | Name of the file containing a command line of the actual executable to be put in the working directory |
| `err_file` | Name of the file to which standard error will be redirected |
| `res_file` | Name of the file to which standard output will be redirected |
| `work_dir` | A directory containing temporary job directories |
| `slots` | Maximal number of jobs to be processed concurrently (0 denotes unlimited) |
|`sleep_time` | Scheduler loop delay (in seconds) |
| `apps` | A list containing IDs of applications for which requests will be handled. If left empty all applications will be served. |

Filenames (`*_file`) should probably be left with their default values unless they conflict with temporary files created by applications.

Only one scheduler with a given ID may be run. If for some reason a scheduler would fail to release its lock, it can be done manually by running a scheduler with the `--removelock` option.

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
Start WeBIAS by calling `webiasd`:
```
$ webiasd server_dir
Starting WeBIAS server
[17/Dec/2012:17:20:29] ENGINE Listening for SIGHUP.
[17/Dec/2012:17:20:29] ENGINE Listening for SIGTERM.
[17/Dec/2012:17:20:29] ENGINE Listening for SIGUSR1.
[17/Dec/2012:17:20:29] ENGINE Bus STARTING
[17/Dec/2012:17:20:29] ENGINE Forking once.
[17/Dec/2012:17:20:29] ENGINE Forking twice.
$
```

Alternatively you may run `webiasd` with a `--foreground` flag to prevent daemonization. This is especially useful during the installation phase, because diagnostic messages in foreground mode are sent to standard output.

### Enable applications
WeBIAS automatically detects application descriptions in the apps directory and pre-loads app definitions. However, each application has to be enabled by the administrator. To to this:
 1. Log into the WeBIAS server as administrator (login: admin).
 2. Go to Administration Panel>Applications.
 3.  Enable applications.

### Start scheduler

Start scheduler by directly calling `webiasschedd`:

```
$ webiasschedd server_dir
[23/Sep/2015:14:39:19] ENGINE Listening for SIGHUP.
[23/Sep/2015:14:39:19] ENGINE Listening for SIGTERM.
[23/Sep/2015:14:39:19] ENGINE Listening for SIGUSR1.
[23/Sep/2015:14:39:19] ENGINE Bus STARTING
[23/Sep/2015:14:39:19] ENGINE Starting up DB logging
[23/Sep/2015:14:39:19] ENGINE Forking once.
[23/Sep/2015:14:39:19] ENGINE Forking twice.
```

WeBIAS scheduler uses Cherrypy for thread management, daemonization and logging. It can be run with a `--foreground` option like `webiasd`.

## Source distribution
Since WeBIAS is made available under the [GNU Affero General Public Licence](http://www.gnu.org/licenses/agpl-3.0.html) you are obliged to make the source code of your installation available for download. To make it easier in the most typical cases we have provided a script called `webias-createsource` which packs all files checked out from the Subversion repository and puts a file `source.zip` in the `media` subdirectory in a given server directory. It should be refreshed after every change to WeBIAS source code.

The link to this file is placed in the page footer.