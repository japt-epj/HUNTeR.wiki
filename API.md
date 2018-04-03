# Teacher
## Create exercise API
* API structure  
  * path: /API/exercise/create
  * method: PUT
  * format: JSON
```
       {
        "title": "IPv4",
        "question": "Was sind private IPv4 Ranges, welche für private Netzwerke genutzt werden können",
        "answerOptions": [
         {"text": "10.0.0.0/8", "answer": true},
         {"text": "127.0.0.0/8", "answer": false},
         {"text": "172.16.0.0/12", "answer": true},
         {"text": "192.168.0.0/16", "answer": true}
        ],
        "explanation": "RFC 1918",
       }
```
## Get Exercices
* API structure  
  * path: /API/exercise/exercises
  * method: GET
  * format: JSON
```
       {
        {
         "exerciseID": "93395058940",
         "title": "IPv4",
         "question": "Was sind private IPv4 Ranges, welche für private Netzwerke genutzt werden können",
         "answerOptions": [
          {"text": "10.0.0.0/8", "answer": true},
          {"text": "127.0.0.0/8", "answer": false},
          {"text": "172.16.0.0/12", "answer": true},
          {"text": "192.168.0.0/16", "answer": true}
         ],
         "explanation": "RFC 1918",
        },
        {...},{...}
       }

```
## Get QR-Code
* API structure  
  * path: /API/exercise/qr
  * method: GET
  * format: JSON
```
       {
        "exerciseID": "93395058940"
       }
```

# Student
## Get exercise API
* API structure  
  * path: /API/exercise/answer
  * method: GET
  * format:
```
       {
        "studentID": "12398572349"
        "exerciseID": "93395058940"
       }
```

## Answer exercise API
* API structure  
  * path: /API/exercise/answer
  * method: POST
  * format:
```
       {
        "studentID": "12398572349"
        "exerciseID": "93395058940"
        "answerOptions": [
         {"text": "10.0.0.0/8", "answer": true},
         {"text": "127.0.0.0/8", "answer": false},
         {"text": "172.16.0.0/12", "answer": false},
         {"text": "192.168.0.0/16", "answer": true}
        ],
        "explanation": "RFC 1918",
       }
```