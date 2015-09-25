All functions are accessible through links in the navigation bar. Each page with its subpages is described below.

## *Application list*

This is the page containing a tree of applications available on the server. This page is visible to everybody, however certain applications may be accessible only to authenticated users. This can be set independently for each application in the *Administration panel*.

## *My requests*

This page is available to all authenticated users. It shows a list of all requests submitted by the user. Each request can be _starred_ by clicking an icon in the leftmost column. Starred requests can be filtered. Each result can be assigned a tag in the result page. Requests can be rerun (only the result of the last run can be viewed). Option *As new* opens a query submission form prefilled with parameters of a chosen request.

## *Administration panel*

This page allows access to all administrative actions, which can be performed through web GUI.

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






## Recovering lost password

Administrator password can be changed and recovered like every other password. However, it can also be reset by calling `webiasd` with a `--changepw` flag.