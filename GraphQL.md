Je stuurt de query uit naar de database toe, en kan rechtstreeks delen er in aanspreken.

De volgende tabellen kunnen `where` en `order` gebruiken:
- Measurement
- Sensor
- Station

StationSensor is enkel als tussentabel.

Voorbeeld input:
```
query {
  stations (where: {
    id: {
      eq: "mockstation_5328f1f993f9"
    }
  }) {
  latitude
  longitude
  onlineStatus
  }
}
```
de output:
```
{
  "data": {
    "stations": [
      {
        "latitude": 50.870927,
        "longitude": 5.518267,
        "onlineStatus": "OFFLINE"
      }
    ]
  }
}
```


Algemene schema:

```
type Measurement {
  timestamp: DateTime!
  stationSensorId: Int!
  sensorValue: String!
  stationSensor: StationSensor!
}

type Sensor {
  id: Int!
  type: String!
  unit: String!
  stationSensors(
    where: StationSensorFilterInput @cost(weight: "10")
  ): [StationSensor!]!
}

type Station {
  id: String!
  lastActivityTimestamp: DateTime!
  batteryLevel: Float
  latitude: Float
  longitude: Float
  name: String
  description: String
  onlineStatus: StationOnlineStatus!
  stationSensors(
    where: StationSensorFilterInput @cost(weight: "10")
  ): [StationSensor!]!
}

type StationSensor {
  id: Int!
  stationId: String!
  sensorId: Int!
  station: Station!
  sensor: Sensor!
  measurements(
    where: MeasurementFilterInput @cost(weight: "10")
  ): [Measurement!]!
}
```