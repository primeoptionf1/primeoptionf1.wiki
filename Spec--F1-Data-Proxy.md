F1 Data Proxy is between the Ergast Motor Racing Developer API and the F1DataService.

This specification will be implemented with Swagger soon.

Until then here are some example responses for Release 0.0.1:

Request:
GET http://ergast.com/api/f1/2014/circuits/silverstone.json

Response:
    {
       "MRData":
       {
           "xmlns": "http://ergast.com/mrd/1.4",
           "series": "f1",
           "url": "http://ergast.com/api/f1/2014/circuits/silverstone.json",
           "limit": "30",
           "offset": "0",
           "total": "1",
           "CircuitTable":
           {
               "season": "2014",
               "circuitId": "silverstone",
               "Circuits":
               [
                   {
                       "circuitId": "silverstone",
                       "url": "http://en.wikipedia.org/wiki/Silverstone_Circuit",
                       "circuitName": "Silverstone Circuit",
                       "Location":
                       {
                           "lat": "52.0786",
                           "long": "-1.01694",
                           "locality": "Silverstone",
                           "country": "UK"
                       }
                   }
               ]
           }
       }
    }

Request:
GET http://ergast.com/api/f1/2014/drivers/hamilton.json

Response:
    {
       "MRData":
       {
           "xmlns": "http://ergast.com/mrd/1.4",
           "series": "f1",
           "url": "http://ergast.com/api/f1/2014/drivers/hamilton.json",
           "limit": "30",
           "offset": "0",
           "total": "1",
           "DriverTable":
           {
               "season": "2014",
               "driverId": "hamilton",
               "Drivers":
               [
                   {
                       "driverId": "hamilton",
                       "permanentNumber": "44",
                       "code": "HAM",
                       "url": "http://en.wikipedia.org/wiki/Lewis_Hamilton",
                       "givenName": "Lewis",
                       "familyName": "Hamilton",
                       "dateOfBirth": "1985-01-07",
                       "nationality": "British"
                   }
               ]
           }
       }
    }

Request:
GET http://ergast.com/api/f1/2014/circuits/silverstone/drivers/hamilton/results.json

Response:
    {
       "MRData":
       {
           "xmlns": "http://ergast.com/mrd/1.4",
           "series": "f1",
           "url": "http://ergast.com/api/f1/2014/circuits/silverstone/drivers/hamilton/results.json",
           "limit": "30",
           "offset": "0",
           "total": "1",
           "RaceTable":
           {
               "season": "2014",
               "circuitId": "silverstone",
               "driverId": "hamilton",
               "Races":
               [
                   {
                       "season": "2014",
                       "round": "9",
                       "url": "http://en.wikipedia.org/wiki/2014_British_Grand_Prix",
                       "raceName": "British Grand Prix",
                       "Circuit":
                       {
                           "circuitId": "silverstone",
                           "url": "http://en.wikipedia.org/wiki/Silverstone_Circuit",
                           "circuitName": "Silverstone Circuit",
                           "Location":
                           {
                               "lat": "52.0786",
                               "long": "-1.01694",
                               "locality": "Silverstone",
                               "country": "UK"
                           }
                       },
                       "date": "2014-07-06",
                       "time": "12:00:00Z",
                       "Results":
                       [
                           {
                               "number": "44",
                               "position": "1",
                               "positionText": "1",
                               "points": "25",
                               "Driver":
                               {
                                   "driverId": "hamilton",
                                   "permanentNumber": "44",
                                   "code": "HAM",
                                   "url": "http://en.wikipedia.org/wiki/Lewis_Hamilton",
                                   "givenName": "Lewis",
                                   "familyName": "Hamilton",
                                   "dateOfBirth": "1985-01-07",
                                   "nationality": "British"
                               },
                               "Constructor":
                               {
                                   "constructorId": "mercedes",
                                   "url": "http://en.wikipedia.org/wiki/Mercedes-Benz_in_Formula_One",
                                   "name": "Mercedes",
                                   "nationality": "German"
                               },
                               "grid": "6",
                               "laps": "52",
                               "status": "Finished",
                               "Time":
                               {
                                   "millis": "8812094",
                                   "time": "2:26:52.094"
                               },
                               "FastestLap":
                               {
                                   "rank": "1",
                                   "lap": "26",
                                   "Time":
                                   {
                                       "time": "1:37.176"
                                   },
                                   "AverageSpeed":
                                   {
                                       "units": "kph",
                                       "speed": "218.239"
                                   }
                               }
                           }
                       ]
                   }
               ]
           }
       }
    }

