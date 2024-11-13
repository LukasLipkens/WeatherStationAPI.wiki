## Algemeen
Wanneer je deze API aanroept, ontvang je de meest recente gegevens van één of meerdere stations. Als je geen specifieke stations opgeeft, worden de gegevens van alle stations teruggestuurd. De parameter measurement bepaalt hoeveel metingen per sensor per station worden geretourneerd en is een verplicht veld.

## API call
.../api/v1/Station/Latest?stationIds={stationId}&measurementAmount={measurementAmount}

## Voorbeelden
**Voorbeeld1:** 2 metingen van elke sensor van alle stations opvragen
.../api/v1/Station/Latest?measurementAmount=2

**Voorbeeld2:** 2 metingen van elke sensor van station 1 & 2 opvragen
.../api/v1/Station/Latest?stationIds=1&stationIds=2&measurementAmount=2

## Resultaat
<pre>
[
  {
    "id": "station_142b2f9336d0",
    "name": "Station A",
    "latitude": 40.7128,
    "longitude": -74.006,
    "description": "Weather station in New York",
    "sensors": [
      {
        "id": 1,
        "unit": "Celsius",
        "type": "Temperature",
        "measurements": [
          {
            "timestamp": "2024-10-15T13:31:17.1232085",
            "value": 22.5
          },
          {
            "timestamp": "2024-10-14T13:31:17.1232072",
            "value": 23.5
          }
        ]
      },
      {
        "id": 2,
        "unit": "%",
        "type": "Humidity",
        "measurements": [
          {
            "timestamp": "2024-10-15T13:31:17.1232087",
            "value": 58
          },
          {
            "timestamp": "2024-10-14T13:31:17.1232082",
            "value": 60
          }
        ]
      }
    ]
  },
  {
    "id": "station_4c7525b1e63c",
    "name": "Station B",
    "latitude": 34.0522,
    "longitude": -118.2437,
    "description": "Weather station in Los Angeles",
    "sensors": [
      {
        "id": 1,
        "unit": "Celsius",
        "type": "Temperature",
        "measurements": [
          {
            "timestamp": "2024-10-16T07:31:17.1232093",
            "value": 18.2
          },
          {
            "timestamp": "2024-10-14T13:31:17.1232089",
            "value": 19.2
          }
        ]
      }
    ]
  }
]
</pre>