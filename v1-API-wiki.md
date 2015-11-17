# Basic information

## How to access it

|Environment   |HTTP |Host                     |Port|Example                              |Remark|
|--------------|-----|-------------------------|----|-------------------------------------|------|
|Remote@Heroku |https|ehr-api.herokuapp.com    |443 |[Link](https://ehr-api.herokuapp.com)|      |
|Local@WebStorm|http |localhost                |3000|[Link](http://localhost:3000)        |      |
|Raspberry Pi  |http |TBC                      |TBC |                                     |It will be a static value|

## How to test API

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

### phone

### name

### token
- Random string with length of 255

### station_integer

## Detail
### user.js

- [Login] `GET /v1/user/`
	- Request

		|Param   |Optional|Type|Sample|Remark|
		|--------|--------|---|---|---|
		|email   |no      |[email](#email)|`"email":"louis@email.com"`||
		|password|no      |[password](#password)|`"password":"asdfwecqpomasl12r2"`||
		|slum_id |?|int|`"slum_id":14214`||

	- Response

		|Param|Optional|Type|Sample|Remark|
		|---|---|---|---|---|
		|email|no|[email](#email)|`"email":"louis@email.com"`||
		|slum_id|?|int|`"slum_id":14214`||
		|token|no|[token]()|?|[Implementation] (https://scotch.io/tutorials/authenticate-a-node-js-api-with-json-web-tokens)|

	- Logic
		1. Basic-Auth decoder into email and password
		2. Search if email exists
		3. if exist, combine password with salt and then hash with SHA-256 into processed password
		4. Compare processed password with `processed_password` in database
		5. if matched, generate token and store it in `token` table
		6. response with token + user info (see "Response")
	- Sample
		- Request
		- Response

- [Sign up] `POST /v1/user/`
	- Request

		|Param|Optional|Type|Sample|Remark|
		|---|---|---|---|---|
		|email|no|email|`"email":"louis@email.com"`||
		|password|no|password|`"password":"asdfwecqpomasl12r2"`||
		|name|no|[name](#name)|||
		|gender|||||

		|Header|Sample|Remark|
		|---|---|---|
		|Basic auth|`Basic dGVzdGluZzoxMjM0NTY3OA==`|Replace it with token?|




- [Update user info] `PUT /v1/user/`
	- Request

		|Param|Optional|Type|Sample|Remark|
		|---|---|---|---|---|
		|email|yes|email|`"email":"louis@email.com"`||
		|password|yes|password|`"password":"asdfwecqpomasl12r2"`||
		|name|no|[name](#name)|||

		|Header|Sample|Remark|
		|---|---|---|
		|Basic auth|`Basic dGVzdGluZzoxMjM0NTY3OA==`|Replace it with token?|

	- Response

		|Param|Optional|Type|Sample|Remark|
		|---|---|---|---|---|


		|Header|Sample|Remark|
		|---|---|---|

- [Search user] `GET /v1/user/search/`
	- Request

		|Param        |Optional|Type           |Sample|Remark|
		|-------------|--------|---------------|------|------|
		|first_name   |yes     |string         |      |      |
		|middle_name  |yes     |string         |      |      |
		|last_name    |yes     |string         |      |      |
		|gender       |yes     |string         |      |      |
		|email        |yes     |[email](#email)|      |      |

		|Header|Sample|Remark|
		|---|---|---|

	- Response

		|Param|Optional|Type|Sample|Remark|
		|---|---|---|---|---|

- [Forget password] `GET /v1/users/forget_password`
	- Request

		|Param        |Optional|Type          |Sample|Remark|
		|-------------|--------|--------------|------|------|

	- Response

		|Param        |Optional|Type          |Sample|Remark|
		|-------------|--------|--------------|------|------|
		
	- Sample


- [Logout] `DELETE /v1/users/logout`
	- Request

		|Param        |Optional|Type          |Sample|Remark|
		|-------------|--------|--------------|------|------|

	- Response

		|Param        |Optional|Type          |Sample|Remark|
		|-------------|--------|--------------|------|------|
		
	- Sample

- [Revoke token] `DELETE /v1/users/token`
	- Request

		|Param        |Optional|Type          |Sample|Remark|
		|-------------|--------|--------------|------|------|

	- Response

		|Param        |Optional|Type          |Sample|Remark|
		|-------------|--------|--------------|------|------|
		
	- Sample

- [Block device] `POST /v1/users/block_device`
	- Request

		|Param        |Optional|Type          |Sample|Remark|
		|-------------|--------|--------------|------|------|

	- Response

		|Param        |Optional|Type          |Sample|Remark|
		|-------------|--------|--------------|------|------|
		
	- Sample

- [Revoke device blockage] `DELETE /v1/users/block_device`
	- Request

		|Param        |Optional|Type          |Sample|Remark|
		|-------------|--------|--------------|------|------|

	- Response

		|Param        |Optional|Type          |Sample|Remark|
		|-------------|--------|--------------|------|------|
		
	- Sample


---

### patient.js

- [Get all info of a patient] `GET /v1/patients/:id`
	- Request
	- Response
	- Sample

- [Get list of patients] `GET /v1/patients/`
	- Request

		|Param           |Optional|Type                               |Sample                |Remark           |
		|----------------|--------|-----------------------------------|----------------------|-----------------|
		|next_station    |yes     |[station integer](#station_integer)|`next_station=1`      |                 |
		|age             |yes     |integer                            |`age=18`              |                 |
		|age_ot          |yes     |integer                            |`age_ot=18`           |ot = older then  |
		|age_yt          |yes     |integer                            |`age_yt=18`           |yt = younger then|
		|slum_id         |yes     |integer                            |`slum_id=2`           |                 |
		|gender          |yes     |text                               |`gender=male`         |                 |
		|blood_type      |yes     |text                               |`blood_type=o`        |                 |
		|country_id      |yes     |integer                            |`country_id=1`        |                 |
		|email           |yes     |[email](#email)                    |`email=louis@mail.com`|                 |
		|related_to_id   |yes     |integer                            |`related_to_id=1`     |                 |
		|phone_country_id|yes     |integer                            |`phone_country_id=1`  |                 |
		|country_id      |yes     |integer                            |`country_id=1`        |                 |

		
	- Response
		- a JSON Array of patients
	- Sample
	
		```
		[
			{}
		]
		```
	
- [Add new patient] `POST /v1/patients/`
	- Request
	- Response
	- Sample

- [Update patient info] `PUT /v1/patients/`
	- Request

		|Param        |Optional|Type                |Sample|Remark|
		|-------------|--------|--------------------|------|------|
		|name         |yes     |[name](#name)        |      |      |
		|email        |yes     |[email](#email)      |      |      |
		|phone        |yes     |[phone](#phone)      |      |      |
		|birthday     |yes     |[birthday](birthday)|      |      |

	- Response
	- Sample
- [Add new visit]
- [Add new triage record]
- [Add new consultation record]
- [Add new pharmacy record]

---

### inventory.js

- GET /v1/inventory/
	- Usage
		- get information about a specific item
		- get list of items (for auto complete)
	- Request
	- Response
	- Sample
- POST /v1/inventory/
	- Usage
	- Request
	- Response
	- Sample
- PUT /v1/inventory/
	- Usage
	- Request
	- Response
	- Sample
- DELETE /v1/inventory/
	- Usage
	- Request
	- Response
	- Sample

- GET /v1/inventory/search/
	- Usage
	- Request
	- Response
	- Sample

---

### static.js

- [Download apk] GET /v1/static/apk/
- [Check if static data needs to be updated] GET /v1/static/update/
	- Request

		|Param        |Optional|Type                |Sample|Remark|
		|-------------|--------|--------------------|------|------|
		|table_id|No|?|

	- Response
		- `0`
			- front end need to update that table
		- `1`
			- front end DON'T need to update that table
	- Sample
		- `https://ehr-testing.heroku.com/v1/static/update?table_id=1&last_update=1445403911769`
