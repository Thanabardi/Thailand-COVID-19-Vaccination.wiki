# Web Service API

The web services provide data access to the public, but only registered staff can modify and update data.

## Authentication

Authentication is required to update vaccination data. Users needed to login first.

    POST /api/users/login

#### Request Headers

| Parameters   | Type             |
| ------------ | ---------------- |
| Accept       | application/json |
| Content-Type | application/json |

#### Request Parameters

| Parameters | Type   | Description              |
| ---------- | ------ | ------------------------ |
| username   | string | The username of the user |
| password   | string | The password of the user |

#### Return

| Parameters | Type   | Description                         |
| ---------- | ------ | ----------------------------------- |
| token      | string | An authentication token of the user |

#### Status Codes

| Code                    | Description                                   |
| ----------------------- | --------------------------------------------- |
| 200 OK                  | The authentication success                    |
| 401 Unauthorized        | The authentication fails                      |
| 404 Not Found           | Worng path                                    |
| 503 Service Unavailable | The server is not ready to handle the request |

Example Request:

    POST /api/users/login
    Host: thailand-vaccination.com
    Accept: application/json
    Content-Type: application/json

    {
    	"user":"admin@email.com",
    	"password":"admin"
    }

Example Respond:

    {
    	"token":"eyJhbGdvcmlJIUzI1Ni…"
    }

## Update Vaccination count

To update vaccination count by province id.

    PATCH /api/vaccine-dose/update/{id}
    PATCH /api/vaccine-type/update/{id}

#### Request Headers

| Parameters    | Type             |
| ------------- | ---------------- |
| Accept        | application/json |
| Content-Type  | application/json |
| Authorization | token            |

#### Request Parameters

`PATCH /api/vaccine-dose/update/{id}`
| Parameters      | Type | Description                   |
|-----------------|------|-------------------------------|
| over_60_1st_dose| int  | Update over_60_1st_dose value |
| total_1st_dose  | int  | Update total_1st_dose value   |
| total_2nd_dose  | int  | Update total_2nd_dose value   |
| total_3rd_dose  | int  | Update total_3rd_dose value   |

`PATCH /api/vaccine-type/update/{id}`
| Parameters     | Type | Description                  |
|----------------|------|------------------------------|
| total_doses    | int  | Update total_doses value     |
| AstraZeneca    | int  | Update AstraZeneca value     |
| Pfizer         | int  | Update Pfizer value          |
| Sinovac        | int  | Update Sinovac value         |
| Sinopharm      | int  | Update Sinopharm value       |
| Moderna        | int  | Update Moderna value         |
| Johnson_Johnson| int  | Update Johnson_Johnson value |

#### Return

| Parameters | Type   | Description   |
| ---------- | ------ | ------------- |
| status     | string | Update status |

#### Status Codes

| Code                    | Description                                   |
| ----------------------- | --------------------------------------------- |
| 200 OK                  | Data updated successfully                     |
| 400 Bad Request         | Cannot update data                            |
| 403 Forbidden           | Unauthenticated user                          |
| 404 Not Found           | Worng path, or province id not found          |
| 503 Service Unavailable | The server is not ready to handle the request |

Example Request:    
`PATCH /api/vaccine-dose/update/1`

    Authorization: Bearer eyJhbGdvcmlJIUzI1Ni…
    Host: thailand-vaccination.com
    Accept: application/json
    Content-Type: application/json

    {
    	"over_60_1st_dose": 49690,
    	"total_1st_dose": 373460,
    	"total_2nd_dose": 348645,
    	"total_3rd_dose": 91399
    }

`PATCH /api/vaccine-type/update/1`

    Authorization: Bearer eyJhbGdvcmlJIUzI1Ni…
    Host: thailand-vaccination.com
    Accept: application/json
    Content-Type: application/json

    {
    	"total_doses": 820701,
    	"AstraZeneca": 349626,
    	"Pfizer": 162654,
    	"Sinovac": 245731,
    	"Sinopharm": 53060,
    	"Moderna": 9645,
    	"Johnson_Johnson": 1
    }

Example Respond:

    {
    	"status": "update successfully"
    }

## Get all Vaccination data

To get vaccination data in every province.

    GET /api/vaccine-dose
    GET /api/vaccine-type

#### Request Headers

| Parameters | Type             |
| ---------- | ---------------- |
| Accept     | application/json |

#### Status Codes

| Code                    | Description                                   |
| ----------------------- | --------------------------------------------- |
| 200 OK                  | Successfully get data                         |
| 400 Bad Request         | Cannot get data                               |
| 404 Not Found           | Worng path                                    |
| 503 Service Unavailable | The server is not ready to handle the request |

Example Request:

    GET /api/vaccine-dose
    Host: thailand-vaccination.com
    Accept: application/json

or

    GET /api/vaccine-type
    Host: thailand-vaccination.com
    Accept: application/json

Example Respond:    
`GET /api/vaccine-dose`

	[
		{
			"id": 1,
			"province": "Krabi",
			"over_60_1st_dose": 49690,
			"total_1st_dose": 373460,
			"total_2nd_dose": 348645,
			"total_3rd_dose": 91399,
			"date": 6/3/22 23:15:00 PM
		}, {...}
	]

`GET /api/vaccine-type`

    [
    	{
    		"id": 1,
    		"province": "Krabi",
    		"total_doses": 820701,
    		"AstraZeneca": 349626,
    		"Pfizer": 162654,
    		"Sinovac": 245731,
    		"Sinopharm": 53060,
    		"Moderna": 9645,
    		"Johnson_Johnson": 1,
    		"date": 6/3/22 23:15:00 PM
    	}, {...}
    ]

## Get Vaccination data by province

To get vaccination data by province.

    GET /api/vaccine-dose/{id}
    GET /api/vaccine-type/{id}

#### Request Headers

| Parameters | Type             |
| ---------- | ---------------- |
| Accept     | application/json |

#### Status Codes

| Code                    | Description                                   |
| ----------------------- | --------------------------------------------- |
| 200 OK                  | Successfully get data                         |
| 400 Bad Request         | Cannot get data                               |
| 404 Not Found           | Worng path, or province id not found          |
| 503 Service Unavailable | The server is not ready to handle the request |

Example Request:

    GET /api/vaccine-dose/1
    Host: thailand-vaccination.com
    Accept: application/json

or

    GET /api/vaccine-type/1
    Host: thailand-vaccination.com
    Accept: application/json

Example Respond:    
`GET /api/vaccine-dose/1`

	{
		"id": 1,
		"province": "Krabi",
		"over_60_1st_dose": 49690,
		"total_1st_dose": 373460,
		"total_2nd_dose": 348645,
		"total_3rd_dose": 91399,
		"date": 6/3/22 23:15:00 PM
	}

`GET /api/vaccine-type/1`

    {
    	"id": 1,
    	"province": "Krabi",
    	"total_doses": 820701,
    	"AstraZeneca": 349626,
    	"Pfizer": 162654,
    	"Sinovac": 245731,
    	"Sinopharm": 53060,
    	"Moderna": 9645,
    	"Johnson_Johnson": 1,
    	"date": 6/3/22 23:15:00 PM
    }
