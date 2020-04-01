# [API](https://docs.corona.lmao-xd.wtf/)

## Version#1

### [Get Global Totals](https://corona.lmao.ninja/all) `/all`
``` js
{
  "cases": 737204,
  "deaths": 34959,
  "recovered": 156263,
  "updated": 1585570456618,
  "active": 545982
}
```

### [Get All Countries Totals](https://corona.lmao.ninja/countries) `/countries`
```js
[
  {
    "country": "USA",
    "countryInfo": {
      "_id": 840,
      "iso2": "US",
      "iso3": "USA",
      "lat": 38,
      "long": -97,
      "flag": "https://raw.githubusercontent.com/NovelCOVID/API/master/assets/flags/us.png"
    },
    "cases": 142793,
    "todayCases": 333,
    "deaths": 2490,
    "todayDeaths": 6,
    "recovered": 4562,
    "active": 135741,
    "critical": 2970,
    "casesPerOneMillion": 431,
    "deathsPerOneMillion": 8,
    "updated": 1585569256336
  },
  ...
]
```

### [Get a Specific Country's Totals](https://corona.lmao.ninja/countries/canada) `/countries/:countryName`
```js
{
  "country": "Canada",
  "countryInfo": {
    "_id": 124,
    "iso2": "CA",
    "iso3": "CAN",
    "lat": 60,
    "long": -95,
    "flag": "https://raw.githubusercontent.com/NovelCOVID/API/master/assets/flags/ca.png"
  },
  "cases": 7474,
  "todayCases": 26,
  "deaths": 92,
  "todayDeaths": 3,
  "recovered": 1114,
  "active": 6268,
  "critical": 120,
  "casesPerOneMillion": 198,
  "deathsPerOneMillion": 2,
  "updated": 1585667107171
}
```

### [Sort All Countries](https://corona.lmao.ninja/countries?sort=todayCases) `/countries?sort={parameter}`
**Query Parameters**
```
cases, todayCases, deaths, todayDeaths, recovered, active, critical, casesPerOneMillion, deathsPerOneMillion
```

## Version #2: JHU CSSE Data Endpoints
(Data from Johns Hopikins University)


### [Get All JHU CSSE](https://corona.lmao.ninja/v2/jhucsse) `/v2/jhucsse`
```js
[
  {
    "country": "Canada",
    "province": "Alberta",
    "updatedAt": "2020-03-29 23:13:52",
    "stats": {
      "confirmed": 621,
      "deaths": 2,
      "recovered": 0
    },
    "coordinates": {
      "latitude": "53.9333",
      "longitude": "-116.5765"
    }
  },
  ...
]
```

### [Get Historical Data](https://corona.lmao.ninja/v2/historical) `v2/historical`
``` js
[
  {
    "country": "Canada",
    "province": "alberta",
    "timeline": {
      "cases": {
        "1/22/20": 0,
        ...
      },
      "deaths":{
        "1/22/20": 0,
        ...
      },
      "recovered":{
        "1/22/20": 0,
        ...
      }
  }
  ...
]
```

### [Get Historical Data by Country Name](https://corona.lmao.ninja/v2/historical/canada/) `/v2/historical/:country`

### [Get Historical Data by Province Name](https://corona.lmao.ninja/v2/historical/canada/ontario) `/v2/historical/:country/:province`

### [Get Historical Data](https://corona.lmao.ninja/v2/historical/all) `/v2/historical/all`
```js
{
  "cases": {
    "1/22/20": 555,
    "1/23/20": 654,
    ...
  },
  "deaths": {
    "1/22/20": 17,
    "1/23/20": 18,
    ...
  }
}
```