All functions are accessible through links in the navigation bar. Each page with its subpages is described below.

## *Application list*

This is the page containing a tree of applications available on the server. This page is visible to everybody, however certain applications may be accessible only to authenticated users. This can be set independently for each application in the *Administration panel*.

## *My requests*

This page is available to all authenticated users. It shows a list of all requests submitted by the user. Each request can be _starred_ by clicking an icon in the leftmost column. Starred requests can be filtered. Each result can be assigned a tag in the result page. Requests can be rerun (only the result of the last run can be viewed). Option *As new* opens a query submission form prefilled with parameters of a chosen request.

## *Administration panel*

This page allows access to all administrative actions, which can be performed through web GUI. It is available to the administrator and permitted power users.

### *Applications*

This page shows a list of all applications for which XML configuration files have been found in the server directory. Several entries in each row are (or may be) clickable:

* XML definition can be downloaded by clicking a link
* Clicking on the number of request of a particular kind opens a page containing a list of these requests
* Applications can be enabled or disabled
* The rightmost column allows to set access permissions to a given application. Available options are: E - everybody, P - power users, A - administrator only.

### *Requests*

This page shows a list of all requests. Each request can be displayed, deleted or rerun. Requests can have one of the following statuses:

* READY -- request has been submitted, but not undertaken by any scheduler
* PROCESSING -- request has been accepted by a scheduler (it may still be waiting in a job queue)
* FINISHED -- request has been processed successfully, results are available
* FAILED -- processing has failed

### *Schedulers*

This page shows WeBIAS schedulers which accept jobs from this server. Request processed by each scheduler can be viewed by clicking the respective number. Column labeled *Last active* shows when a scheduler accessed a database for the last time. If it is too far in the past, it indicates that a scheduler is not working properly.

#### Log

An event log of a scheduler.

#### Locks

List of locks made by a scheduler. These locks guarantee, that two schedulers with the same ID cannot operate simultaneously. Schedulers tries to create a lock immediately after launch, and removes it when finished. If a scheduler crashes, its lock has to be removed manually by running `webiasschedd` with a flash `--removelock`. Locks can have one of the following statuses:

* NORMAL -- lock is still active or has been removed normally
* FORCED -- lock has been removed manually after scheduler crash

### *Users*

This pages shows a list of all users. There are four different types of entries in this list:

* *Anonymous* - first row in the table pertains to activity of anonymous users
* *admin* - administrator
* registered users
* unregistered users

Registered users can have one of the following statuses:

* *OK* - confirmed and active account
* *NEW* - newly registered, activation e-mail sent
* *BLOCKED* - user blocked by the administrator

The following options are available for each user (some do not apply to all types):

* requests submitted by the users can be viewed
* *Delete* - delete account (applies to users not having submitted any requests)
* *Resend* - resend activation e-mail (applies to unconfirmed registered users)
* *Block* - block user access (applies to registered users)
* *Unblock* - unblock user access (applies to blocked users)
* *Role* - change user's role (normal or power user)
* *ACL* - edit permissions (applies to power users)

#### *ACL*

This page allows to set permissions of a given user to perform administrative tasks on chosen applications and/or schedulers.

The following privileges can be set for each application:

* *Administration* - perform administrative tasks (currently enable/disable application, view XML description)
* *Submit queries* - submit queries to application with *A* permission
* *Receive reports* - receive cyclic reports on application activity
* *View requests* - view all request submitted for the application (including password protected requests submitted by registered users)

The following privileges can be set for each scheduler:

* *Administration* - perform administrative tasks (currently view logs)
* *Receive reports* - receive cyclic reports on scheduler activity
* *View requests* - view all request processed by the scheduler (including password protected requests submitted by registered users)

## *Statistics*

Usage statistics of the server. This page is available to administrator and permitted power users.

### *Errors*

Shows a list of exceptions which were encountered by a WeBIAS server. There is the following data for each entry:

* date
* remote IP
* remote domain
* URL
* HTTP request status
* session ID
* raw HTTP request	
* Python traceback

### *Hits*

Shows a list of recent HTTP requests.

### *Server log*

Shows recent entries in the log.

### *Sessions*

Shows recent sessions. A session is a continuous series of hits made from one IP address. Lists of hits and requests made during a session are available as well.

## *Reports*

This page allows administrator and permitted power users to edit their preferences for receiving periodic reports of site activity.

For each kind of report the following frequencies are available:

* *N* - never
* *W* - weekly
* *D* - daily
* *H* - hourly
* *M* - every minute

If a report has been ever prepared, date of the last report is given.

### *Applications*

The following reports for each application are available:

* *Failed* - failed requests
* *Submitted* - submitted requests
* *Waiting* - requests which are waiting
* *Successful* - requests successfully fulfilled

### *Schedulers*

The following reports for each scheduler are available:

* *Failure* - failed requests
* *Success* - requests successfully fulfilled
* *Processing* - requests being processed
* *Start/stop* - start/stop events
* *No response* - scheduler not responding

### *WeBIAS server*

The following reports are available:

* *Heartbeat* - trivial report confirming, that the server is running
* *New sessions* - HTTP sessions
* *Server log* - new entries in server log
* *User login* - user login events
* *User registration* - newly registered users
* *Web errors* - failed HTTP requests

## Recovering lost password

Administrator password can be changed and recovered like every other password. However, it can also be reset by calling `webiasd` with a `--changepw` flag.