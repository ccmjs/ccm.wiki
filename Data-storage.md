## Service for Data Management
The _ccm_ framework provides a service for component developers for data management. It allows the usage of _ccm_ datastores. A _ccm_ datastore can manage datasets in one of three choosable data levels and can also be used autonomously of _ccm_ components for easy data management. The different data levels are described below. _ccm_ datastores are intended to be universal and provide a simple uniform API for basic CRUD operations to create, read, update and delete datasets.

### Data Level 1: Local Object
On the first level the data will be managed in an local object. Than all managed datasets are fugitive data which are gone by leaving the actual opened website.
> config.js
```javascript
    var component = {

        config: {
            "store": ["ccm.store", { local: 'dataset.json' }]
        },


        Instance: function () {

            /**
             * own reference for inner functions
             * @type {Instance}
             */
            const self = this;

            this.start = callback => {

                /*
                 * Gets all data
                 */
                const data = self.store.get();
                console.log(data);

                /*
                 * Gets Dataset with key ""
                 */
                self.store.get('key', function(value) {
                    console.log(value);
                });

                callback && callback();
            };

        }

    };
```

### Data Level 2: Client-side Database
On the second level the data will be managed in a client-side database. Than all managed data is still there after page reload. This is specially interesting for offline functionality.

### Data Level 3: Server-side Database
On the third level the data will be managed in any server-side database of choice. The server must have an _ccm_ compatible interface. Than all managed datasets are stored persistently on a server and they are not bound to a specific client. Different network protocols are possible for communication between client and server. In case of realtime communication with Web Socket as network protocol for a _ccm_ datastore with data level 3, the server informs every active client about changing data sets. Then a _ccm_ component which uses such a datastore can react to this changes. That means mostly to update immediately content in the frontend.