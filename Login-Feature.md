# Authentication
- Apply access token & refresh token mechanism
## How to it works?
- Step 1: After the user login successfuly, the server will return access token & refresh token in the response. FE side will store both tokens (in local stogare or cookie...)
- Step 2: Each API request behind FE will attach the access token in the header and then call API.
- Step 3: If the server reponsed with HTTP status 401 and message: "Token has expried", FE need to call API `/refresh-token` using the refresh token. The server will return new both access token and refresh token.

# Authorization
- Apply Role-based access control.

In the database, create new tables:
- user
- role
- permission
- user_role (intermediary table between user and role)
- role_permission (intermediary table between role and permission)