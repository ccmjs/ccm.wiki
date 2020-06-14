## Service for Data Management
The _ccm_ framework provides a service for component developers for data management. It allows the usage of _ccm_ datastores. A _ccm_ datastore can manage datasets in one of three choosable data levels and can also be used autonomously of _ccm_ components for easy data management. The different data levels are described below. _ccm_ datastores are intended to be universal and provide a simple uniform API for basic CRUD operations to create, read, update and delete datasets.

### Data Level 1: Local Object
On the first level the data will be managed in an local object. Than all managed datasets are fugitive data which are gone by leaving the actual opened website.

```javascript
var component = {

    config: {
        "store": ["ccm.store", {local: 'dataset.json'}]
    },

    Instance: function () {

        /**
         * own reference for inner functions
         * @type {Instance}
         */
        const self = this;

        this.start = async () => {

            /*
             * Gets all data
             */
            const data = await self.store.get();
            console.log(data);

            /*
             * Gets Dataset with key "key"
             */
            await self.store.get('key', function (value) {
                console.log(value);
            });    
        };
    }
};
```
> dataset.json
```json
[
  {
    "key": 1,
    "value": {
      "first_name": "Brok",
      "last_name": "Kopje"
    }
  },
  {
    "key": 2,
    "value": {
      "first_name": "Raddie",
      "last_name": "Grout"
    }
  },
  {
    "key": 3,
    "value": {
      "first_name": "Filide",
      "last_name": "Dalziell"
    }
  }
]
```

### Data Level 2: Client-side Database
On the second level the data will be managed in a client-side database. Than all managed data is still there after page reload. This is specially interesting for offline functionality.

```javascript
var component = {

    config: {
        "store": ["ccm.store", { name: 'data-level-2' }]
    },

    Instance: function () {

        /**
         * own reference for inner functions
         * @type {Instance}
         */
        const self = this;

        this.start = async () => {

            /*
             * Set multiple data
             */

            await self.store.set({
                "key": 1,
                "value": {
                    "first_name": "Brok",
                    "last_name": "Kopje"
                }
            });

            await self.store.set({
                "key": 2,
                "value": {
                    "first_name": "Raddie",
                    "last_name": "Grout"
                }
            });

            await self.store.set({
                "key": 3,
                "value": {
                    "first_name": "Filide",
                    "last_name": "Dalziell"
                }
            });

            /*
             * Get all data
             */
            const data = await self.store.get();

            /*
             * Iterate through all data
             */
            data.forEach(function (element) {
                console.log(element);
            });

            /*
             * Get value of data with key "2"
             */
            await self.store.get(2, function (value) {
                console.log(value);
            });

            /*
             * Update dataset with key "2" and values given
             */
            await self.store.set({
                "key": 2,
                "value": {
                    "first_name": "Elicia",
                    "last_name": "Giorgini"
                }
            });

            /*
             * Deletes dataset with key "2"
             */
            await self.store.del(2);

            /*
             * Create dataset with auto created key
             */
            let autoKey = await self.store.set({
                "value": {
                    "first_name": "Elicia",
                    "last_name": "Giorgini"
                }
            });
        };
    }
};
```

### Data Level 3: Server-side Database
On the third level the data will be managed in any server-side database of choice. The server must have an _ccm_ compatible interface. Than all managed datasets are stored persistently on a server and they are not bound to a specific client. Different network protocols are possible for communication between client and server. In case of realtime communication with Web Socket as network protocol for a _ccm_ datastore with data level 3, the server informs every active client about changing data sets. Then a _ccm_ component which uses such a datastore can react to these changes. That means mostly to update immediately content in the frontend.

```javascript
var component = {

    config: {
        "store": [ "ccm.store", { name: 'data-level-3', url: 'http://path/to/server/interface' }]
    },

    Instance: function () {

        /**
         * own reference for inner functions
         * @type {Instance}
         */
        const self = this;

        this.start = async () => {

            /*
             * Set multiple data
             */

            await self.store.set({
                "key": 1,
                "value": {
                    "first_name": "Brok",
                    "last_name": "Kopje"
                }
            });

            await self.store.set({
                "key": 2,
                "value": {
                    "first_name": "Raddie",
                    "last_name": "Grout"
                }
            });

            await self.store.set({
                "key": 3,
                "value": {
                    "first_name": "Filide",
                    "last_name": "Dalziell"
                }
            });

            /*
             * Get all data
             */
            const data = await self.store.get();

            /*
             * Iterate through all data
             */
            data.forEach(function (element) {
                console.log(element);
            });

            /*
             * Get value of data with key "2"
             */
            await self.store.get(2, function (value) {
                console.log(value);
            });

            /*
             * Update dataset with key "2" and values given
             */
            await self.store.set({
                "key": 2,
                "value": {
                    "first_name": "Elicia",
                    "last_name": "Giorgini"
                }
            });

            /*
             * Deletes dataset with key "2"
             */
            await self.store.del(2);


            /*
             * Create dataset with auto created key
             */
            let autoKey = await self.store.set({
                "value": {
                    "first_name": "Elicia",
                    "last_name": "Giorgini"
                }
            });
        };
    }
};
```
***
### See also
* [https://github.com/akless/ccm/wiki/Data-Management](https://github.com/akless/ccm/wiki/Data-Management)
