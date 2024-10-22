## Algemeen
Wanneer je deze API aanroept, ontvang je alle gegevens van één sensor binnen een station, inclusief het tijdstip van de meting, het sensor-ID, het station-ID, en de gemeten waarde. Zowel het station-ID als het sensor-ID zijn verplichte velden.

## API call
.../api/v1/Measurement/station/{stationId}/sensor/{sensorId}

## Voorbeeld
../api/v1/Measurement/station/1/sensor/1

## Resultaat
<pre>
[
  {
    "timestamp": "2024-10-08T17:11:17.6227682",
    "stationId": 1,
    "sensorId": 1,
    "value": 23.5
  },
  {
    "timestamp": "2024-10-14T13:31:17.1232072",
    "stationId": 1,
    "sensorId": 1,
    "value": 23.5
  },
  {
    "timestamp": "2024-10-15T13:31:17.1232085",
    "stationId": 1,
    "sensorId": 1,
    "value": 22.5
  }
]
</pre>