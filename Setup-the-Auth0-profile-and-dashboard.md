Setup the Auth0 profile and dashboard

Here we will be explaining how the Auth0 is being profiled and got ready for the project integration

(a) Sign up into the Portal [From Here](https://auth0.com/)
using a custom domain identifier


(b) Create an Application to get client_id and Client Secret

- Add the Application your are building as the call back URL as _https://localhost:44386/swagger/oauth2-redirect.html_
- On the **Connection **Tab, allow the Connection to the database you will create on step (c)

(c) Create a Connection
- Get the Database Connection Name 
- On the **Application **Tab Allow the Application you created in (b) to have access to the database you created


(d) Create an API
-Set the Identifier to the URL of the application you are integrating to eg. _https://localhost:44386/_
- On the Permission Tab, set the access permissions as 

* "readAccess"-"Access read operations"	
* "writeAccess"-"Access write operations"

those will be the scope of the permissions





