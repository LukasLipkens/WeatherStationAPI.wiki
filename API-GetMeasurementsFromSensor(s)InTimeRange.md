## Algemeen:
Deze API-endpoint levert data op van één of meerdere sensoren van een specifiek station binnen een opgegeven tijdsperiode. Als er geen sensor-ID's worden meegegeven, zal de API automatisch de gegevens van alle sensoren op het opgegeven station verstrekken. Wanneer er geen startdatum wordt aangegeven, wordt standaard de huidige datum min 7 dagen gebruikt. Als de einddatum niet wordt opgegeven, wordt de huidige datum als einddatum genomen.

## API call:
.../api/Measurement/station/{stationId}?sensors={sensorId}&sensors={sensorId}&startDateTime={startDateTime}&endDateTime={endDateTime}

## Voorbeelden
**Voorbeeld1:** Data van alle sensoren in station (id=1) van de afgelopen 7 dagen <br />
.../api/v1/Measurement/station/1

**Voorbeeld2:** Data van sensor 1-3 in station (id=1) van de afgelopen 7 dagen <br />
../api/v1/Measurement/station/1?sensors=1&sensors=2&sensors=3

**Voorbeeld3:** Data van sensor 1-3 in station (id=1) vanaf 1 September 2024 <br />
../api/v1/Measurement/station/1?sensors=1&sensors=2&sensors=3&startDate=2024-9-1

**Voorbeeld4:** Data van sensor 1-3 in station (id=1) van 1 September 2024 tot 1 Oktober 2024<br />
../api/v1/Measurement/station/1?sensors=1&sensors=2&sensors=3&startDate=2024-9-1&endDate=2024-10-1

## Resultaat:
<pre>
[
  {
    "id": 1,
    "unit": "Celsius",
    "type": "Temperature",
    "measurements": [
      {
        "timestamp": "2024-10-08T17:11:17.6227682",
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
        "timestamp": "2024-10-08T17:11:17.6227686",
        "value": 60
      }
    ]
  }
]
</pre>
