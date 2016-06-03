Welcome to the railschallenge-city-watch wiki!
Show all responder
URL: http://localhost:3000/responders
Method: GET
response: 
[{"id":1,"category":"Fire","name":"fire-1","available":false,"on_duty":true,"created_at":"2016-06-03T05:59:50.890Z","updated_at":"2016-06-03T05:59:50.890Z"},{"id":2,"category":"Fire","name":"fire-1","available":false,"on_duty":true,"created_at":"2016-06-03T06:00:06.361Z","updated_at":"2016-06-03T06:00:06.361Z"}]

Create a responder
URL: http://localhost:3000/responders
Method: POST
body:
{
 "category": "Fire",
"name": "name",
"available": "1",
"on_duty": "1"
}
response: Responder was successfully created.

Destroy a responder
URL: http://localhost:3000/responders/:id
Method: DELETE
response: Responder was successfully destroyed.


