Example:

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
        "observe": {...}  // key, keys or query to define observed datasets (MongoDB only, default: all)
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
