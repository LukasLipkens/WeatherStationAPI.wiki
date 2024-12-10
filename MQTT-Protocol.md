## MQTT Protocol

Op deze pagina vindt u de info over het dataformaat wat verstuurd wordt door de weerstations.

## Topics

De volgende topics worden gebruikt door het weerstation

### Alle station info
/weatherstations/#

Wanneer je subscribed op deze topic krijg je al de berichten van al de stations.
Deze berichten bevatten berichten van al de onderstaande topics.

### Per station
/weatherstations/{station_id}/#

Wanneer je subscribed op deze topic krijg je enkel de berichten die relevant zijn voor het ingevulde station.

### Metingen per station
/weatherstations/{station_id}/measurements

Wanneer je subscribed op deze topic krijg je al de berichten die metingen bevatten van het ingevulde station.

### Locatie gegevens per station
/weatherstations/{station_id}/location

Wanneer je subscribed op deze topic krijg je al de berichten die locatie gegevens bevatten van het ingevulde station

### Info gegevens per station 
/weatherstations/{station_id}/info

Wanneer je subscribed op deze topic krijg je al de berichten die info gegevens bevatten van het ingevulde station

## Data formaat
De data wordt altijd verstuurd als JSON

### Measurement
<pre>
{
  "temperature(C)": 23.32,
  "humidity(%)": 42.0625,
  "pressure(HPa)": 1021.018
}
</pre>

### Location
<pre>
{
  "latitude": 50.928815967438155,
  "longitude": 5.395283301180942
}
</pre>

### Info 
<pre>
{
  "name": "ucll-station",
  "password": "password"
}
</pre>

Work in progress


