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
    "onlineStatus": "Online",
    "batteryLevel": null,
    "latitude": 50.928815967438155,
    "longitude": 5.395283301180942,
    "name": "ikwilfietsen",
    "description": null,
    "sensors": [
      {
        "id": 1,
        "unit": "C",
        "type": "temperature",
        "measurements": [
          {
            "timestamp": "2024-11-27T13:50:56.6789852",
            "sensorValue": "24.08"
          }
        ]
      },
      {
        "id": 2,
        "unit": "%",
        "type": "humidity",
        "measurements": [
          {
            "timestamp": "2024-11-27T13:50:56.7168103",
            "sensorValue": "44.29395"
          }
        ]
      },
      {
        "id": 3,
        "unit": "HPa",
        "type": "pressure",
        "measurements": [
          {
            "timestamp": "2024-11-27T13:50:56.754758",
            "sensorValue": "1028.425"
          }
        ]
      }
    ]
  }
]
</pre>