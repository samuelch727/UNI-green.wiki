## signup user
#### Create new user. <br/>
url: /api/user/signup (post)<br/>
body example: <br/>{<br/>"username":"alex",<br/>"password":"pass123",<br/>"tel":"12345678",<br/>"email":"alex@gmail.com"<br/>}
<br/>
return json example: <br/>{<br/>"user": {<br/>&nbsp;&nbsp;&nbsp;&nbsp;"_id":"60d41fe884ef39d35d587f36",<br/>&nbsp;&nbsp;&nbsp;&nbsp;"username":"alex",<br/>&nbsp;&nbsp;&nbsp;&nbsp;"token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0ZWwiOiIxMjM0NTY3OCIsImVtYWlsIjoic2FtdWVsQGVtYWlsLmNvbSIsInVzZXJJRCI6IjYwZDQxZmU4ODRlZjM5ZDM1ZDU4N2YzNiIsInVzZXJuYW1lIjoic2FtdWVsY2giLCJzdWJ1c2VycyI6WyI2MGQ0MjAwZDg0ZWYzOWQzNWQ1ODdmM2IiLCI2MGQ0MjAxNzg0ZWYzOWQzNWQ1ODdmM2YiXSwiaWF0IjoxNjI0NTE1MzgxLCJleHAiOjE2MjQ1MTcxODF9.qMUJvEJLgW3ORzEPcQW2PG08CvRJUru9yjblGWBMOfg",<br/>&nbsp;&nbsp;&nbsp;&nbsp;"subusers":[]<br/>&nbsp;&nbsp;&nbsp;&nbsp;}<br/>}

## login user
#### login user. return token and user data if credentials are correct. Either username or email is needed.
url: /api/user/login
body example: <br/>{<br/>"username":"alex",<br/>"password":"pass123"<br/>}
<br/>
return json example: <br/>{<br/>"user": {<br/>&nbsp;&nbsp;&nbsp;&nbsp;"_id":"60d41fe884ef39d35d587f36",<br/>&nbsp;&nbsp;&nbsp;&nbsp;"username":"alex",<br/>&nbsp;&nbsp;&nbsp;&nbsp;"token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ0ZWwiOiIxMjM0NTY3OCIsImVtYWlsIjoic2FtdWVsQGVtYWlsLmNvbSIsInVzZXJJRCI6IjYwZDQxZmU4ODRlZjM5ZDM1ZDU4N2YzNiIsInVzZXJuYW1lIjoic2FtdWVsY2giLCJzdWJ1c2VycyI6WyI2MGQ0MjAwZDg0ZWYzOWQzNWQ1ODdmM2IiLCI2MGQ0MjAxNzg0ZWYzOWQzNWQ1ODdmM2YiXSwiaWF0IjoxNjI0NTE1MzgxLCJleHAiOjE2MjQ1MTcxODF9.qMUJvEJLgW3ORzEPcQW2PG08CvRJUru9yjblGWBMOfg",<br/>&nbsp;&nbsp;&nbsp;&nbsp;"subusers":[<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;{<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"_id":"60d4200d84ef39d35d587f3b", <br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"schoolid":"60d4200d84ef39d35d587f3b",<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"name":"Chan Tai Man",<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"sid":"1155000000"<br/>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br/>&nbsp;&nbsp;&nbsp;&nbsp;]<br/>&nbsp;&nbsp;&nbsp;&nbsp;}<br/>}