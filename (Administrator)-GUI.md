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

This page shows a list of all requests. 



### *Schedulers*

### *Users*






## Recovering lost password

Administrator password can be changed and recovered like every other password. However, it can also be reset by calling `webiasd` with a `--changepw` flag.