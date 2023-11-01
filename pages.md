# Pages

### the Home page
it is the main page that is rendered when u start the app. the route is:   http://127.0.0.1:5173/

### the Login page
It is the page that give the user the possibility to login by providing his email and password . the route is:  http://127.0.0.1:5173/login

### the Register page
It is the page that give the user the possibility to Register by providing a valid email that does not exist in the database, a name and a valid password. the route is:  http://127.0.0.1:5173/login

### the Activate page
When the user register successfully, he will receive an email with constructions to verify his account. After following the instructions, he gets an activate page confirmation  . the route is:  http://127.0.0.1:5173/activate/?token={token}

### the Forget Password page
It is the page that give the user the possibility to recover his account and set a password in case he forgot his current one. the user must provide his email and wait for a mail with instructions. the route is:  http://127.0.0.1:5173/forgetpassword

### the Reset Password page
It is the page that give the user the possibility to set a new password after clicking on the email link he was sent, then do a new valid password. the route is:  http://127.0.0.1:5173/reset-password/?token={token}

### the Client Home page
it is the page shown to the user ( only client) when the login is good. the route is http://127.0.0.1:5173/client

### the Delivery Home page
it is the page shown to the user ( only Delivery men) when the login is good. the route is http://127.0.0.1:5173/delivery_men

### the Manager Home page
it is the page shown to the user ( only manager ) when the login is good. the route is http://127.0.0.1:5173/manager

### the Unauthorize page
it is the page shown to any user when he is trying to access a route he doesnt have the right role for . the route is http://127.0.0.1:5173/unauthorize 