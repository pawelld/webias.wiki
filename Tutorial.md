In this tutorial we show how to install WeBIAS and deploy a simple application. For explanation of WeBIAS and its architecture see pages: [[Home]], [[Architecture]]. Complete description of XML syntax used in application definitions and full documentation of application deployment can be found [[here|Deployment]].

In this tutorial we will assume that the user has all privileges necessary. Depending on the security policies some of the following steps may require superuser privileges.

#### Download WeBIAS from the Python Package Index

WeBIAS can be easily installed from the PyPI repository. `easy_install` will attempt to download all required dependencies. Some dependencies, however, may require compilation and thus depend on packages that cannot be installed automatically (eg. on Ubuntu `mysql...` requires `python-dev` to be installed).

```
$ easy_install webias
Searching for webias
Best match: WeBIAS 1.0.1
Processing WeBIAS-1.0.1-py2.7.egg
Adding WeBIAS 1.0.1 to easy-install.pth file
Installing webias-createsource script to /usr/local/bin
Installing webias-createdir script to /usr/local/bin
Installing webiasd script to /usr/local/bin
Installing webiasschedd script to /usr/local/bin

Using /usr/local/lib/python2.7/dist-packages/WeBIAS-1.0.1-py2.7.egg
Processing dependencies for webias
Finished processing dependencies for webias
```

#### Setup a MySQL database

WeBIAS requires an SQL database. In this tutorial we assume that a MySQL server is configured and running on the same host. 

We start with launching a MySQL commandline client.

```
$ mysql -p
Enter password:
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 40
Server version: 5.5.44-0ubuntu0.14.04.1 (Ubuntu)

Copyright (c) 2000, 2015, Oracle and/or its affiliates. All rights reserved.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> 
```

Then we create a database (called `WeBIAS_tutorial`).

```
mysql> CREATE DATABASE WeBIAS_tutorial; 
Query OK, 1 row affected (0.00 sec) 
```

And a user with full privileges and a password (`WeBIAS_tutorial` and `s3cr3t` respectively).

```
mysql> CREATE USER WeBIAS_tutorial@localhost; 
Query OK, 0 rows affected (0.00 sec) 

mysql> GRANT ALL PRIVILEGES ON WeBIAS_tutorial.* TO WeBIAS_tutorial@localhost; 
Query OK, 0 rows affected (0.00 sec) 

mysql> SET PASSWORD FOR WeBIAS_tutorial@localhost = PASSWORD('s3cr3t'); 
Query OK, 0 rows affected (0.00 sec)
```

This concludes steps, that have to be done manually on the MySQL server. The database will be populated with tables, when WeBIAS is launched for the first time.

#### Database configuration

All files pertaining to an instance of a WeBIAS server are stored in a directory tree. We will call a root of this tree *a server directory*. This allows to easily maintain several instances of WeBIAS on a single host. A server directory can be created automatically by running a `webias-createdir` command. In this example we will assume that all server directories are stored in `/var/webias`. This is not mandatory.

```
$ webias-createdir /var/webias/my_server
```

The newly created directory contains a template config file, which has to be customized.

```
$ cd /var/webias/my_server/
$ vim conf/config.ini
```

Uncommenting and setting a proper value to all the variables commented with a single `#` is mandatory. However, if some are not supplied WeBIAS will try to behave sanely, and only functionality dependent on missing options will not work.

We will start with configuring a database connection. In the `[Database]` section uncomment all the variables and set `db_login` and `db_password` to match the values you chose when creating your MySQL database.

```
db_login = WeBIAS_tutorial
db_password = s3cr3t
db_host = localhost
db_name = WeBIAS_tutorial
```

We can now try and launch WeBIAS server.

```
$ webiasd --foreground .
[03/Oct/2015:23:58:18] ENGINE Options admin_name, admin_email in config section Mail are not set. Site administrator is not set. No contact information will be displayed in page footer.
[03/Oct/2015:23:58:18] ENGINE Options smtp_login, smtp_password, smtp_host, smtp_mail_from in config section Mail are not set. Sending e-mails will SILENTLY fail.
[03/Oct/2015:23:58:18] ENGINE Listening for SIGHUP.
[03/Oct/2015:23:58:18] ENGINE Listening for SIGTERM.
[03/Oct/2015:23:58:18] ENGINE Listening for SIGUSR1.
[03/Oct/2015:23:58:18] ENGINE Filename of access log for WeBIAS server not set. Logging will be performed only to standard output.
[03/Oct/2015:23:58:18] ENGINE Filename of error log for WeBIAS server not set. Logging will be performed only to standard output.
[03/Oct/2015:23:58:18] ENGINE Option server_ssl_port not set and WeBIAS is not acting as a proxy. SSL will be disabled, and all connections will be unencrypted. DO NOT USE THIS CONFIGURATION IN THE PRODUCTION ENVIRONMENT.
[03/Oct/2015:23:58:18] ENGINE Bus STARTING
[03/Oct/2015:23:58:18] ENGINE Starting up DB logging
[03/Oct/2015:23:58:18] ENGINE Started monitor thread 'Autoreloader'.
[03/Oct/2015:23:58:18] ENGINE PID 501 written to '/tmp/WeBIAS-0.0.0.0:80.pid'.
[03/Oct/2015:23:58:18] ENGINE Started monitor thread 'ReportSender'.
[03/Oct/2015:23:58:18] ENGINE Started monitor thread 'CleanupUsers'.
[03/Oct/2015:23:58:18] ENGINE Started monitor thread '_TimeoutMonitor'.
[03/Oct/2015:23:58:18] ENGINE Serving on http://0.0.0.0
[03/Oct/2015:23:58:18] ENGINE Bus STARTED
```

There are several warnings regarding missing parameters, but the server is operational. It can be accessed at the address `http://localhost/`.

![WeBIAS](https://github.com/pawelld/webias/blob/master/doc_images/config1.png)

#### Server configuration 

The server can be run, but without configuration several components will fail to function.

In order to send e-mails to users an SMTP credentials have to be provided in the [Mail] section. Enter  

```
smtp_login = webias
smtp_password = XXX
smtp_host = smtp.mydomain.com
smtp_mail_from = webias@mydomain.com
```

Set the name and e-mail address of the site administrator to display in the webpage footer.

```
admin_name = Joe Admin
admin_email = joe@mydomain.com
```

These settings apply to both WeBIAS servers and schedulers. If these services run on different machines and use the same config file, SMTP server should be reachable from all of them.

In the `[Server]` section choose a name for your WeBIAS site, set the URL address and directory of your website. Suppose you wanted to deploy "WeBIAS site" on your local computer, no proxy involved, to be accessible at http://localhost/my_webias address, you could use the following configuration:

```
name = WeBIAS site
root = /my_webias
server_url = http://localhost/%(root)s
css_url = %(root)s/media/WeBIAS.css

proxy = False
server_host = 0.0.0.0
server_port = 80
```

**Attention:** The presented configuration does not use SSL. It is inappropriate in most cases because it does not guarantee security and confidentiality of user queries.

Unconmment `access_log` and `error_log` fields. Their default values are safe to use in most cases.

```
access_log = /var/log/WeBIAS/access.log
error_log = /var/log/WeBIAS/error.log
```

WeBIAS servers and schedulers monitor their `config.ini` files and restart automatically whenever a config file is changed. Assuming that you have not introduces syntax errors or settings which prevent WeBIAS from starting your server should be still running, and it is enough to reload the page in the browser to see effects of changes.

![WeBIAS](https://github.com/pawelld/webias/blob/master/doc_images/config2.png)

#### Set administrator password

After the fresh install administrator account is disabled. It can be enabled by setting administrator's e-mail and password using a command line invocation. Still in the WeBIAS server directory set the administrator's e-mail address and password for the default `admin` account.

```
$ sudo webiasd --changepw .
Enter administrator e-mail: webiasadmin@mydomain.com
Enter password: 
Re-enter password: 
```

Now you can log in as an administrator in the browser.

#### Configuring scheduler

In this tutorial we will use the a batch scheduler, which simply executes jobs on the host it is running on, and manages job queue itself. To enable default scheduler uncomment `type`, `sched_id` and `work_dir` fields in the `[Scheduler]` section.

```
type = batch
sched_id = Default
cmd_file = BIAS.cmd
err_file = BIAS.status
res_file = BIAS.result
work_dir = /var/spool/WeBIAS/
runner = /var/webias/my_server/runner.py
pid_file = /tmp/WeBIASsched-%(sched_id)s.pid
```

You also have to create a working directory (`work_dir`) and give proper permissions for an effective UID scheduler will be running under. Variable `runner` points to a Python script which is used to execute an actual job. This script is automatically installed in the server directory, and if, as in out case, a batch scheduler is used, it doesn't have to be adjusted. However, this script has to be accessible on hosts which actually perform computations (e.g. cluster nodes when a job scheduling system is used), and if the server directory is not available there, it has to be manually put in a proper place, and `runner` variable has to reflect its location.

Scheduler daemon is started with the similar invocation as a server. `--foreground` flag prevents daemonization.

```
$ webiasschedd --foreground .
[06/Oct/2015:00:44:24] ENGINE Server root directory not given. Assuming 
'/'.
[06/Oct/2015:00:44:24] ENGINE Options admin_name, admin_email in config 
section Mail are not set. Site administrator is not set. No contact 
information will be displayed in page footer.
[06/Oct/2015:00:44:24] ENGINE Option server_url in config section Server 
is not set. Using http://lab8/ instead.
[06/Oct/2015:00:44:24] ENGINE Options smtp_login, smtp_password, 
smtp_host, smtp_mail_from in config section Mail are not set. Sending 
e-mails will SILENTLY fail.
[06/Oct/2015:00:44:24] ENGINE Listening for SIGHUP.
[06/Oct/2015:00:44:24] ENGINE Listening for SIGTERM.
[06/Oct/2015:00:44:24] ENGINE Listening for SIGUSR1.
[06/Oct/2015:00:44:24] ENGINE Filename of access log for WeBIAS server 
not set. Logging will be performed only to standard output.
[06/Oct/2015:00:44:24] ENGINE Filename of error log for WeBIAS server 
not set. Logging will be performed only to standard output.
[06/Oct/2015:00:44:25] ENGINE Invalid or missing server_map.xml.
[06/Oct/2015:00:44:25] ENGINE Option server_ssl_port not set and WeBIAS 
is not acting as a proxy. SSL will be disabled, and all connections will 
be unencrypted. DO NOT USE THIS CONFIGURATION IN THE PRODUCTION 
ENVIRONMENT.
[06/Oct/2015:00:44:25] ENGINE Bus STARTING
[06/Oct/2015:00:44:25] ENGINE Starting up DB logging
[06/Oct/2015:00:44:25] ENGINE Started monitor thread '_TimeoutMonitor'.
[06/Oct/2015:00:44:25] ENGINE Started monitor thread 'ReportSender'.
[06/Oct/2015:00:44:25] ENGINE Started monitor thread 'CleanupUsers'.
[06/Oct/2015:00:44:25] ENGINE Started monitor thread 'Autoreloader'.
[06/Oct/2015:00:44:25] ENGINE PID 28736 written to 
'/tmp/WeBIAS-0.0.0.0:80.pid'.
[06/Oct/2015:00:44:26] ENGINE Serving on http://0.0.0.0
[06/Oct/2015:00:44:26] ENGINE Bus STARTED
[06/Oct/2015:00:44:35] ENGINE Started monitor thread 'Session cleanup'.
```

#### Web GUI

If everything went right you should be able to see WeBIAS main site by entering http://localhost/my_webias into the address bar of your web browser.

![WeBIAS](https://github.com/pawelld/webias/blob/master/doc_images/config7.png)

Click "Log in" and type in the default login name (admin) and the password you set.

![WeBIAS](https://github.com/pawelld/webias/blob/master/doc_images/config8.png)

This is the administrator's main page.

![WeBIAS](https://github.com/pawelld/webias/blob/master/doc_images/config9.png)

Navigate to Administration Panel - Schedulers. You should be able to see that the default scheduler is running.

![WeBIAS](https://github.com/pawelld/webias/blob/master/doc_images/config10.png)

#### Creating your own application - a random numbers generator

We will now create and deploy a simple application which generates a sequence of random numbers. We start with an application description. Create a file called `random.xml` in the `apps/` subdirectory with the following content:

```XML
<bias>

<application id="Random" name="random" info="Random Numbers Generator">
    <description>
		Generate random numbers from a specific range!
    </description>
    <setup>
        <param_template>/var/webias/my_server/random/rand.py --count=${count.PCDATA} --min=${min.PCDATA} --max=${max.PCDATA}</param_template>
    </setup>
    
    <parameters>
		<email/>
		<section id="SectionInput" title="Random numbers generator"/>
		<text
			id="count"
			name="How many numbers to generate"
			info="count"
			optional="no"
		/>

		<text
			id="min"
			name="Beginning of a range"
			info="min"
			optional="no"
		/>

		<text
			id="max"
			name="End of range"
			info="max"
			optional="no"
		/>
    </parameters>
</application>

</bias>
```

Application definitions in `apps/` directory are automatically discovered when the server is relaunched. It can be done explicitly by shutting down and restarting or we can take advantage of the fact, that `config.ini` (and other files like discovered application definitions) are being monitored.

```
$ touch conf/config.ini
```

Application definition should be loaded now, but by default all new applications are disabled. Log in as an administrator, navigate to Administration panel - Applications. 

![WeBIAS](https://github.com/pawelld/webias/blob/master/doc_images/config11.png)

Click `Enable` in the `Action` column.

Now your application is listed on the main WeBIAS page.

![WeBIAS](https://github.com/pawelld/webias/blob/master/doc_images/config12.png)

On clicking the link you'll be taken to the application submit page. This is what it looks like for an unregistered (anonymous) user. Note that you will not be asked to enter your e-mail address if you're logged in.

![WeBIAS](https://github.com/pawelld/webias/blob/master/doc_images/config13.png)

Fill in the textfields and click `Submit`. Your request is scheduled to run.

![WeBIAS](https://github.com/pawelld/webias/blob/master/doc_images/config14.png)

This request will of course fail because out application (namely `/var/webias/my_server/random/rand.py`) does not exist yet. The following Python script will do the job: 

```Python
#!/usr/bin/python
 
from optparse import OptionParser
from random import randint
 
parser=OptionParser()
 
parser.add_option('--count', type=int, dest='count')
parser.add_option('--min', type=int, dest='min')
parser.add_option('--max', type=int, dest='max')
(options,args) = parser.parse_args()
 
i = 0
numbers=[randint(options.min, options.max) for i in range(options.count)]

print "<RandomResult><numbers>"

for n in numbers:
    print "    <number>%d</number>"%n

print "</numbers></RandomResult>"
```

Make sure to apply execute permissions on rand.py:
```
$ chmod +x rand.py
```

The script gives results in XML format on its standard output. When run from the command line it looks like this:

```
$ ./rand.py --count=3 --min=0 --max=5
<RandomResult><numbers>
    <number>4</number>
    <number>1</number>
    <number>2</number>
</numbers></RandomResult>
```

The application should work now. Try to create a new request or rerun a previous failed one.

![WeBIAS](https://github.com/pawelld/webias/blob/master/doc_images/config3.png)

The presentation of parameters and results is generic, and although the application is usable it doesn't look at it best. We will improve this by using custom templates. 

Create `templates/random/param_table.genshi` file with the following content:
```XML
<html xmlns="http://www.w3.org/1999/xhtml" xmlns:py="http://genshi.edgewall.org/" py:strip="">
<div id="center">

	<p><strong>Numbers to generate: </strong>${query.tree.count.PCDATA}</p>
	<p><strong>Range from:</strong> ${query.tree.min.PCDATA} <strong>to:</strong> ${query.tree.max.PCDATA}</p>

</div>
</html>
```

To enable this template an entry has to be added in the `<setup> tag in `random.xml`:

```XML
<param_table_template>/var/webias/my_server/templates/random/param_table.genshi</param_table_template>
```

This template is usable immediately, and affects the presentation of already submitted queries.

![WeBIAS](https://github.com/pawelld/webias/blob/master/doc_images/config4.png)

We can customize presentation of results in a similar way. Create `templates/random/result_table.genshi` file with the following content:
```XML
<html xmlns="http://www.w3.org/1999/xhtml" xmlns:py="http://genshi.edgewall.org/" py:strip="">
<div id="center">
    <p>The following numbers were drawn:</p>
    <p><py:for each="n in result.tree.numbers.number">${n.PCDATA} </py:for></p>
</div>
</html>
```

As before, we have to add a reference to a custom template in application configuration (inside the `<setup>` tag):

```XML
<result_table_template>/var/webias/my_server/templates/random/result_table.genshi</result_table_template>
```

Change in XML definition of an active application restarts the server, and makes the change effective immediately.

![WeBIAS](https://github.com/pawelld/webias/blob/master/doc_images/config5.png)
