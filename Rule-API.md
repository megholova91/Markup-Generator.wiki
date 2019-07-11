* Purpose : This is an additional API for adding new concepts with tag and attributes.

* URL : `/create-rule`

* Method : `POST`

* Request body : 
  
  Required :

  `concept=<string>`

  `tag=<string>`

  `attributes=[{

     name: <string>,

     fixedValue: <string>, //constant string for attribute

     textValue: <boolean> // true if placeholder is needed in attribute value

   }]`

* Success response :

   Code : `200`

   Content : `{ status: "SUCCESS", message: "Added new rule successfully"}`

* Error response :

   Code : `400`

   Content : `{ status: "ERROR", "message": [<List of error messages>]}`

* Sample call :

   `curl -X POST \

    http://localhost:8000/create-rule \

    -H 'Content-Type: application/json' \

    -d '{

	"concept" : "links",

	"tag" : "a",

	"attributes" : [{

		"name": "href",

		"fixedValue": "",

		"textValue": true
	}]
    }'`
