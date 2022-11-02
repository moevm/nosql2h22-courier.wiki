## Requests from front-end to backend

### Request
| Name | Method   | Link  | request  | body  |
|---|---|---|---|---|
|  All orders |GET   |  `{HOST}/api/orders?filters={}` | {orders:{"all orders"}  | Non-binding arguments<br><br>In `Filter args` table|
| Current order  |  GET | `{HOST}/api/orders?filters={id:"909-E5"}`  |  {currentOrder:{...}} |   |
| Login  | POST  |  `{HOST}/api/login` |  {<br>token: "jwt_token",<br> user:{current User}<br>}  | {<br>email:"shit",<br> password:"123456789"<br>}  |
|Auth|POST|`{HOST}/api/auth`|{<br>token: "jwt_token",<br> user:{current User}<br>}|{<br>token:"..."<br>}|   
|Current tracker |POST|`{HOST}/api/tracker/find`|{<br>current_tracker _nfo:{...}<br>}|{<br>id:"909-E5"<br>}|    
|Shifts|POST|`{HOST}/api/shifts`|{<br>name:" ",<br>type:" ",<br>time:" "<br>}|                      

 ### Filter args

 | Name | Method   | Args  | 
|---|---|---|
|Orders|GET|`id:"text"`<br>`adress:"text"`<br>`delivertime:'numberSec'`<br>`cost:'number'`<br>`dimensions:"text"`<br>`ispaid:'boolean'`<br>`status:'number'`|`contains in the line`<br>`contains in the line`<br> `contains in the line`<br>`contains in the line`<br>`contains in the line`<br>  |   


