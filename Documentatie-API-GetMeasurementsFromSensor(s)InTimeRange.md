# API GetMeasurementsFromSensor(s)InTimeRange

**Algemeen:**
Deze API-endpoint levert data op van één of meerdere sensoren van een specifiek station binnen een opgegeven tijdsperiode. Als er geen sensor-ID's worden meegegeven, zal de API automatisch de gegevens van alle sensoren op het opgegeven station verstrekken. Wanneer er geen startdatum wordt aangegeven, wordt standaard de huidige datum min 7 dagen gebruikt. Als de einddatum niet wordt opgegeven, wordt de huidige datum als einddatum genomen.

**API call:**
.../api/Measurement/station/{stationId}?sensors={sensorId}&sensors={sensorId}&startDateTime={startDateTime}&endDateTime={endDateTime}

***


**Voorbeeld1, Data van alle sensoren in station (id=1) van de afgelopen 7 dagen:**
.../api/v1/Measurement/station/1


