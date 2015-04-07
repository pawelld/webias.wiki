WeBIAS comprises two basic components: a webserver frontend and computational backend. These components may be installed on separate servers and communicate through the SQL database.

WeBIAS webserver is a standalone HTTP server using CherryPy engine. Each URL is mapped to a certain Python method. Nested paths are achieved by assigning objects to attributes named as consecutive path members. The last path element corresponds to a method in the innermost object.

SQLAlchemy is used for database communication. Each table has a corresponding Python class. Objects of these classes are returned by queries or created new and added to database sessions.

WeBIAS makes heavy use of XML. In all cases Gnosis XML is used to convert XML to Python objects. Each tag in XML file is converted to an object of a class named like its tag. Tag attributes are mapped to object attributes. Tags contained within a tag are mapped to attributes or arrays depending on their number. Form fields in application definition are mapped to objects of class Field and its subclasses. Extending WeBIAS to support additional types of fields requires creating additional subclasses. This class hierarchy is also reflected during form rendering (i.e. all subclasses of a class X will be rendered as fields of class X unless specified differently).

All templating is done using the Genshi engine. Every aspect of the site can be easily customized by adjusting a proper template. There is no HTML hardcoded in Python programs.

WeBIAS handles user authentication and authorization. All sensitive communication is done over HTTPS. WeBIAS can be configured to either handle HTTPS directly or be used behind a proxy. In latter case it is necessary for the proxy to add a proper flag indicating whether the connection is encrypted to the HTTP header. Usernames and hashed passwords are stored in the SQL database. There exists one predefined administrator account. The internal authorization mechanisms handles three roles (anonymous user, authenticated used and admin). Access to applications may be limited to a subset of roles or a certain set of users.

Computations are managed by schedulers which take requests registered in the database and run computations. WeBIAS guarantees proper separation between multiple schedulers.

All files (supplied by users as parameters, and computed) are stored in a database. Schedulers are responsible for downloading proper files to a temporary directory where a job is run and uploading resulting files. No data has to be stored in the filesystem, no filesystem files are served.