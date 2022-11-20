## Requests from front-end to backend

### Requests for orders
| Name | Method   | Request  | Response  | Body  |
|---|---|---|---|---|
|  All orders |GET   |  `/api/orders?filters={}` | {orders:{"all orders"}  | Non-binding arguments<br><br>In `Filter args` table|
| Current order  |  GET | `/api/orders?filters={id:"909-E5"}`  |  {currentOrder:{...}} |   |
| Login  | POST  |  `/api/login` |  {<br>token: "jwt_token",<br> user:{current User}<br>}  | {<br>email:"shit",<br> password:"123456789"<br>}  |
|Auth|POST|`/api/auth`|{<br>token: "jwt_token",<br> user:{current User}<br>}|{<br>token:"..."<br>}|   
|Current tracker |POST|`/api/tracker/find`|{<br>current_tracker_info:{...}<br>}|{<br>id:"909-E5"<br>}|    
|User orders|GET|`/api/orders?filters={token="jwt_token"}`|{orders:[order1, order2, ...]|     
|Orders for specified courier|POST|  `/api/orders` | {orders:{[order1, order2, ...]}}  | { "courier_info": {key:val}|                

 ### Filter args

 | Name | Method   | Args  | 
|---|---|---|
|Orders|GET|`id:"text"`<br>`adress:"text"`<br>`delivertime:'numberSec'`<br>`cost:'number'`<br>`dimensions:"text"`<br>`ispaid:'boolean'`<br>`status:'number'`|`contains in the line`<br>`contains in the line`<br> `contains in the line`<br>`contains in the line`<br>`contains in the line`<br>  |   