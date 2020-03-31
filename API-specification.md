### Welcome to the Spring-Cloud wiki!
### Following are Specifications of four APIs in spring cloud project.

# Show all users
Get a list of all users (id, first name, last name, address, email) from existing AWS MySQL database credit_card_db

## •	URL
/api/users
## •	Method:
GET
## •	URL Params
None
## •	Success Response:
o	Code: 200
Content: {"id":1,"firstName":"andrew","lastName":"cuomo","emailId":“this@gmail”,"address":"ny"} {"id":2,"firstName":"Sundar ","lastName":" Pichai ","emailId":“this@gmail”,"address":"sf"} …

## •	Sample Call:
•	http://ec2-34-217-67-130.us-west-2.compute.amazonaws.com:8080/api/users/

•	curl -X GET http://ec2-34-217-67-130.us-west-2.compute.amazonaws.com:8080/api/users

Result:
[{"id":3,"firstName":"thisname","lastName":"lastname","emailId":"sf","address":"california"},{"id":33,"firstName":"thisname","lastName":"lastname","emailId":"sfds","address":"california"},{"id":323,"firstName":"thisname","lastName":"lastname","emailId":"california","address":"sfds@sdf"},{"id":333,"firstName":"thisname","lastName":"lastname","emailId":"sfds","address":"california"},{"id":352,"firstName":"adsftony","lastName":"456stark","emailId":"stark@gmail.com","address":"street3"}…







# Show user by ID
Return a single user.
## •	URL
/api/users/{id}
## •	Method:
GET
## •	URL Params
Required:
id=[Long]
## •	Data Params
None
## •	Success Response:
o	Code: 200
Content: {"id":1,"firstName":"andrew","lastName":"cuomo","emailId":“this@gmail”,"address":"ny"}
## •	Error Response:
o	Code: 404 NOT FOUND
Content: HttpStatus.NOT_FOUND
## •	Sample Call:
http://ec2-34-217-67-130.us-west-2.compute.amazonaws.com:8080/api/users/93953

curl -X GET http://ec2-34-217-67-130.us-west-2.compute.amazonaws.com:8080/api/users/93953

{"id":93953,"firstName":"Ramsfesh","lastName":"23Fadatare","emailId":null,"address":"street1"}
# Create user  
Create a user with unique ID, first name, last name, address, email.
## •	URL
/api/users/{id}/{first}/{last}/{add}/{email}
## •	Method:
POST
## •	URL Params
Required:
id=[Long], first=[String] , last =[String], address =[String], email =[String]
## •	Data Params
None
## •	Success Response:
o	Code: 200

## •	Error Response:
o	Code: 409  
Content: HttpStatus.CONFLICT
## •	Sample Call:
curl -X POST  http://ec2-34-217-67-130.us-west-2.compute.amazonaws.com:8080/api/users/1111/andrew/cuomo/ny/ny@gmail.com

# Delete user  
Delete a user by ID
## •	URL
/api/users/{id}
## •	Method:
DELETE
## •	URL Params
Required:
id=[Long]
## •	Data Params
None
## •	Success Response:
o	Code: 200

## •	Error Response:
o	Code: 404  
Content: HttpStatus.NOT_FOUND
## •	Sample Call:
curl -X DELETE http://ec2-34-217-67-130.us-west-2.compute.amazonaws.com:8080/api/users/3


