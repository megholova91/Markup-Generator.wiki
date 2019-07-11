* Purpose : Takes feed string and concepts (with start and end index) as input and produces formatted markup 
            consisting of tags specific for that concept.

* URL : `/create-markup`
* Method : `POST`
* Request body : 
  
  Required :

  `feed=<string>`

  `extractor=[{
     start: <start index>,
     end: <end index>,
     concept: <string>
   }]`

* Success response :

   Code : `200`

   Content : `{ status: "SUCCESS", message: <formatted string>}`

* Error response :

   Code : `400`

   Content : `{ status: "ERROR", "message": [<List of error messages>]}`

* Sample call :

   `curl -X POST \
    http://localhost:8000/create-markup \
    -H 'Content-Type: application/json' \
    -d '{
	"feed" : "Obama visited Facebook headquarters: http://bit.ly/xyz @elversatile",
	"extractor" : [{
		"start": 0,
		"end": 4,
		"concept": "entity"
	},
	{
		"start": 37,
		"end": 53,
		"concept": "links"
	},
	{
		"start": 56,
		"end": 67,
		"concept": "twitter username"
	}]
    }'`
