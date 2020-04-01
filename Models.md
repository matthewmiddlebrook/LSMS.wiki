# General
These are the data models that will either be sent to or received from the API. All payloads will be in JSON format. The structure of the model is subject to change depending on customer requirements or technical changes. The documentation will always be up to date so please refer to them to ensure that you do not experience any issues on the client side.

## Plane Model
| **Key** | **Value Type** |
| --- | --- |
| id | String |
| tailNumber | String |
| owner | String |
| name | String |
| model | String |
| manufacturer | String |
| lastGPS | [Geopoint](https://github.com/matthewmiddlebrook-acu/LSMS/wiki/Models#geopoint-model) |
| lastActiveTime | [Timestamp](https://github.com/matthewmiddlebrook-acu/LSMS/wiki/Models#timestamp-model) |
| hobbsTime | Number |
| components | [String] |

The Geopoint and Timestamp value types are custom types and their models are listed under the Helper Models category. 

**Example**

```js
{
"id":"IXekWhyhcYmAViJp1tXC",
"name":"Spirit of the world",
"components":["vuyb97v824b","67fwvuol83g","2387bfwjhbcd"],
"lastGPS":{"_latitude":87.8372,"_longitude":74.32784},
"model":"777-200LR",
"manufacturer":"Boeing",
"hobbsTime":4873,
"lastActiveTime":{"_seconds":1576130400,"_nanoseconds":0},
"tailNumber":"DL200",
"owner":"randomGeneratedClientId"
}
```

## Component Model
| **Key** | **Value Type** |
| --- | --- |
| id | String |
| planeId | String |
| type | String |
| model | String |
| manufacturerName | String |
| currentTime | Number |
| maxTime | Number |

**Example**

```js
{
"id":"PckIbRz7Wce8CuiTJbS9",
"manufacturerName":"Falcon & Swift",
"planeId":"haiXav0EO6Q9cUf1h8e1",
"type":"altimeter",
"currentTime":4362,
"model":"ALTN6INF-3",
"maxTime":5000
}
```

## Location Model
| **Key** | **Value Types** |
| --- | --- |
| planeId | String |
| gpsLocation | [Geopoint](https://github.com/matthewmiddlebrook-acu/LSMS/wiki/Models#geopoint-model) |
| hobbsTime | Number |
| timeStamp | [Timestamp](https://github.com/matthewmiddlebrook-acu/LSMS/wiki/Models#timestamp-model) |

The Geopoint and Timestamp value types are custom types and their models are listed under the Helper Models category. 

**Example**

```js
{
"timeStamp":{"_seconds":1581356669,"_nanoseconds":17000000},
"hobbsTime":3897,
"planeId":"randomGeneratedPlaneId",
"gpsLocation":{"_latitude":34.43274,"_longitude":-99.7331}
}
```
## Helper Models

These models are found nested in other models so as to represent information that cannot be expressed as a single value.

### Geopoint Model
| **Key** | **Value Type** |
| --- | --- |
| _latitude | Number |
| _longitude | Number |

**Example**

```js
{
"_latitude":87.8372,
"_longitude":74.32784
}
```

### Timestamp Model
| **Key** | **Value Type** |
| --- | --- |
| _seconds | Number |
| _nanoseconds | Number |

**Example**

```js
{
"_seconds":1576130400,
"_nanoseconds":0
}
```

