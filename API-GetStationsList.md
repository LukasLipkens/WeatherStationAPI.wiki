## Algemeen
Wanneer je deze API aanroept, ontvang je een lijst van alle stations, inclusief hun ID, naam, breedtegraad (latitude), lengtegraad (longitude) en beschrijving. Er hoeven geen parameters te worden meegegeven bij het verzoek.

## API call
.../api/v1/Station/getList

## Resultaat
<pre>
[
  {
    "id": 1,
    "name": "Station A",
    "latitude": 40.7128,
    "longitude": -74.006,
    "description": "Weather station in New York"
  },
  {
    "id": 2,
    "name": "Station B",
    "latitude": 34.0522,
    "longitude": -118.2437,
    "description": "Weather station in Los Angeles"
  }
]
</pre>

