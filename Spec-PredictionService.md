Example responses for Release 0.0.1

Request: 
    POST /prediction/predict

Response:
   {
    "success": true
   }

Request:
    GET /prediction/predictresult

Response:
    {
    "success": true,
    "predictions": [
        {
            "driver": "hamilton",
            "circuit": "silverstone",
            "position": 1,
            "result": "correct"
        }
    ]
    }