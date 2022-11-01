All orders
<br>
[GET]
{HOST}/api/orders?filters={}
request: {all orders} 

Current order
[GET]
{HOST}/api/orders?filters={id:"909-E5"}
request: {info current order} 

Login
[POST]
{HOST}/api/login
body: {email:"shit", password:"123456789"}
request: {token: "JWT.Token", user:{All info about current user}} 

Current tracker
[POST]
{HOST}/api/tracker?id="909-E5"
request: {current_tracker _nfo:{}