The _ccmjs_ cloud service for data management on ccm2.inf.h-brs.de supports push notifications. A client-side service worker can subscribe for push notifications. A push notification is triggered when a dataset in the server-side database has changed. The client-side can specify which datasets in which datastores are observed.

Example for POST params to subscribe for push notifications:

```js
{
  "sub": {
    "endpoint": "...",    // unique endpoint identifier
    "keys": {
      "auth": "...",      // authentication secret
      "p256dh": "..."     // public key
    },
    "proxy": "...",       // proxy URL (default: no proxy)
    "db": "mongo|redis",  // database name (default: "mongo")
    "stores": [
      {
        "name": "...",    // datastore name (MongoDB: collection name)
        "observe": {...}  // key, keys or query (MongoDB only) to define observed datasets (default: all)
      }
    ],
    "token": "...",       // token of already logged in user (optional)
    "realm": "..."        // realm of already logged in user (only if a token is passed)
  }
}
```

Examples for `observe`:

```js
"dataset_A"
```

```js
[ "dataset_A", "dataset_B", ... ]
```

```js
{ "key": "value" }
```

```js
[ "dataset_A", { "key": "value" }, ... ]
```

Examples for `stores`:

```js
"store_A"
```

```js
{
  "name": "store_A",
  "observe": ...
}
```

```js
[ "store_A", "store_B", ... ]
```

```js
[
  {
    "name": "store_A",
    "observe": ...
  },
  {
    "name": "store_B",
    "observe": ...
  },
  ...
]
```

```js
[
  "store_A",
  {
    "name": "store_B",
    "observe": ...
  },
  ...
]
```
