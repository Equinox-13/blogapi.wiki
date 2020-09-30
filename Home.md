Welcome to the blogapi wiki!

**User Authentication:**
- Authentication is the process by which a user can register for a new account, log in with it, and log out.

- Django REST framework provides four different built-in authentication options and there are many third-party packages that offers additional features like JSON web tokens(JWTs)


**Basic Authentication:**
When a client makes an HTTP request, it is forced to send an approved authentication credential before access is granted.

**Session Authentication:**
the client authenticates with its credentials (username/password) and then receives a session ID from the server which is stored as a cookie. This session ID is then passed in the header of every future HTTP request.

**Token Authentication:**
Token-based authentication is stateless: once a client sends the initial user credentials to the server, a unique token is generated and then stored by the client as either a cookie or in local storage. This token is then passed in the header of each incoming HTTP request and the server uses it to verify that a user is authenticated.



