## Basic information

### How to access it

|Environment   |HTTP |Host                     |Port|Example|Remark|
|--------------|-----|-------------------------|----|-------|------|
|Remote@Heroku |https|ehr-testing.herokuapp.com|443 |[Link](https://ehr-testing.herokuapp.com)|      |
|Local@Heroku  |http |localhost                |5000|[Link](http://localhost:5000)      |      |
|Local@WebStorm|http |localhost                |3000|[Link](http://localhost:3000)      |      |


### How to test API

#### Postman

- What is it?
- How to install it?
- How to use it?

#### JMeter
- What is it?
- How to install it?
- How to use it?

## Data format

### password
- Minimal length is 8 character
- Must contain at least 1 arabic number (0-9)
- Must contain at least 1 english character (a-z, A-Z)
- - Must only consists of these characters
	- a-z
	- A-Z
	- 0-9
	- !#$%&'*+-/=?^_`{|}~
- Sample:
	- !#$%&'*+7OPLKJHGFDSAZjhgfdsazxcvbnm

### email
- Minimal length is 3
- Must contain "@" not as the first nor last character
- "." Must not be the first nor last character
- Must only consists of these characters
	- a-z
	- A-Z
	- 0-9
	- !#$%&'*+-/=?^_`{|}~

### address

### phone_number

### name

### token

## Detail

### user

- GET /v1/user/
	- Usage
		- Login
	- Input

		|Param|Optional|Type|Sample|Remark|
		|---|---|---|---|---|
		|email|no|[email](email)|`"email":"louis@email.com"`||
		|password|no|[password](password)|`"password":"asdfwecqpomasl12r2"`||
		|slum_id|?|int|`"slum_id":14214`||

	- Output
		
		|Param|Optional|Type|Sample|Remark|
		|---|---|---|---|---|
		|email|no|[email](email)|`"email":"louis@email.com"`||
		|slum_id|?|int|`"slum_id":14214`||
		|token|no|[token]()|?|[Implementation] (https://scotch.io/tutorials/authenticate-a-node-js-api-with-json-web-tokens)|
		
	- Sample
		- Input
		- Output

- POST /v1/user/
	- Usage
		- Sign up
	- Input
			
		|Param|Optional|Type|Sample|Remark|
		|---|---|---|---|---|
		|email|no|email|`"email":"louis@email.com"`||
		|password|no|password|`"password":"asdfwecqpomasl12r2"`||
		|name|no|[name](name)|||
		|gender|||||
		||||||
		
		|Header|Sample|Remark|
		|---|---|---|
		|Basic auth|`Basic dGVzdGluZzoxMjM0NTY3OA==`|Replace it with token?|

    
		

- PUT /v1/user/
	- Usage
		- Update user info
	- Input

		|Param|Optional|Type|Sample|Remark|
		|---|---|---|---|---|
		|email|yes|email|`"email":"louis@email.com"`||
		|password|yes|password|`"password":"asdfwecqpomasl12r2"`||
		|name|no|[name](name)|||

		|Header|Sample|Remark|
		|---|---|---|
		|Basic auth|`Basic dGVzdGluZzoxMjM0NTY3OA==`|Replace it with token?|

	- Output
		
		|Param|Optional|Type|Sample|Remark|
		|---|---|---|---|---|
		
		
		|Header|Sample|Remark|
		|---|---|---|
		
- GET /v1/user/search/
	- Usage
		- Searching
	- Input

		|Param        |Optional|Type          |Sample|Remark|
		|-------------|--------|--------------|------|------|
		|first_name   |yes     |string        |      |      |
		|middle_name  |yes     |string        |      |      |
		|last_name    |yes     |string        |      |      |
		|gender       |yes     |string        |      |      |
		|email        |yes     |[email](email)|      |      |
		
		|Header|Sample|Remark|
		|---|---|---|
		
	- Output	

		|Param|Optional|Type|Sample|Remark|
		|---|---|---|---|---|
		
- GET /v1/users/forget_password
	- Usage
		- Reset password
	- Input
	- Output
	- Sample

### patient

- GET /v1/patients/:id
	- Usage
		- get basic info about a patient
	- Input
	- Output
	- Sample

- GET /v1/patients/basics
	- Usage
	- Input
	- Output
	- Sample
- POST /v1/patients/basics
	- Usage
		- Create new patient
	- Input
	- Output
	- Sample

- PUT /v1/patients/basics
	- Usage
		- update basic info of a patient
	- Input
		
		|Param        |Optional|Type                |Sample|Remark|
		|-------------|--------|--------------------|------|------|
		|name         |yes     |[name](name)        |      |      |
		|email        |yes     |[email](email)      |      |      |
		|phone        |yes     |[phone](phone)      |      |      |
		|birthday     |yes     |[birthday](birthday)|      |      |
		
	- Output
	- Sample
- GET /v1/patients/progress/
	- Usage
	- Input
	- Output
	- Sample
- POST /v1/patients/progress/
	- Usage
	- Input
	- Output
	- Sample
- PUT /v1/patients/progress/
	- Usage
	- Input
	- Output
	- Sample

- GET /v1/patients/consultation/
	- Usage
		- get all information about a consultation
	- Input
	- Output
	- Sample
- POST /v1/patients/consultation/
	- Usage
		- add new consultation
	- Input
	- Output
	- Sample
- PUT /v1/patients/consultation/
	- Usage
		- update consultation
	- Input
	- Output
	- Sample

- GET /v1/patients/search/
	- Usage
	- Input
	- Output
	- Sample

### inventory

- GET /v1/inventory/
	- Usage
		- get information about a specific item
		- get list of items (for auto complete)
	- Input
	- Output
	- Sample
- POST /v1/inventory/
	- Usage
	- Input
	- Output
	- Sample
- PUT /v1/inventory/
	- Usage
	- Input
	- Output
	- Sample
- DELETE /v1/inventory/
	- Usage
	- Input
	- Output
	- Sample

- GET /v1/inventory/search/
	- Usage
	- Input
	- Output
	- Sample