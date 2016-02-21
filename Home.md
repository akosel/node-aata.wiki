### Get Schedule Documents

#### Response Payload
Route ID Specified
```
{ routeAbbr: '1',
  label: 'Rt 1: Pontiac  - Dhu Varren',
  htmlLinks: 
   [ { link: 'http://www.theride.org/Portals/0/Documents/1SchedulesMapsAndTools/RtMaps/Current/1fromDtwn.pdf',
       description: 'Rt 1 From Downtown PDF' },
     { link: 'http://www.theride.org/Portals/0/Documents/1SchedulesMapsAndTools/RtMaps/Current/1toDtwn.pdf',
       description: 'Rt 1 To Downtown PDF' } ],
  modified: '2015-01-14T09:46:11.127' }
```

No route ID specified
```
[{ routeAbbr: '1',
  label: 'Rt 1: Pontiac  - Dhu Varren',
  htmlLinks: 
   [ { link: 'http://www.theride.org/Portals/0/Documents/1SchedulesMapsAndTools/RtMaps/Current/1fromDtwn.pdf',
       description: 'Rt 1 From Downtown PDF' },
     { link: 'http://www.theride.org/Portals/0/Documents/1SchedulesMapsAndTools/RtMaps/Current/1toDtwn.pdf',
       description: 'Rt 1 To Downtown PDF' } ],
  modified: '2015-01-14T09:46:11.127' }, ...]
```

### Get Stop Timepoints

#### Response Payload
```
[{ stopID: '1027',
    abbreviation: '1',
    name: 'N- Beakes St. west of Summit St.',
    description: '',
    sequence: 28,
    isTimePoint: true,
    directionID: 1,
    directionName: 'To Downtown',
    lattitude: '42286874',
    longitude: '-83743942' }, ...]
```

### Get Stops on Route

#### Response Payload
```
[{ stopID: '1105',
    abbreviation: '1',
    name: 'W- Fifth Ave south of Huron',
    description: '',
    sequence: 30,
    isTimePoint: false,
    directionID: 1,
    directionName: 'To Downtown',
    lattitude: '42281063',
    longitude: '-83746110' }, ...]
```

### Get Route Names

#### Response Payload

Route ID specified
```
{ routeOffsetID: 1,
    routeAbbr: '1',
    name: 'Pontiac - Dhu Varren' }
```

No route ID specified
```
[{ routeOffsetID: 1,
    routeAbbr: '1',
    name: 'Pontiac - Dhu Varren' }, ...]
```

### Get Bus Locations

#### Response Payload
```
[{ Id: '50489705',
    routeAbbr: '6',
    adherence: -3,
    timestamp: '00:08:59.5814547',
    lat: 422403875,
    longitude: -837492868,
    busNum: 469,
    routeDirection: 'to Ypsilanti/Mj',
    timePointName: 'Briarwood Mall - MC Sports',
    timePointAltName: 'N - Briarwood Cir at MC Sports',
    crossingTime: '5:42 PM',
    timePointStopID: '2762' }, ...]
```