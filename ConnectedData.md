
Idea is to connected data elements to others directly.

This would allow sharing cached data

Review lit.dev Controllers
https://lit.dev/docs/composition/controllers/


```js
class UserData extends DataElement {

    // how to set up listener
    // the default in the EventMap "self"
    // would need to change to "default"
    // then a defaultListner property on the EventMap instance
    // would be by default set to this but then can be changed.
    // -OR-
    // just use "parent" that points to parentListner or this.parentElement
    // should the default of EventMap be "parent" or just that default in DataElement
    // eventsListenAt: "parent"

    get connectedData() {
        return [{

            // or just use parentListner
            defaultListener: this.parentElement,

            element: "user-list-data",
            linkState: [{
                from: "state", // from connected data element
                to: "state" // to this element
            }],
            linkState: ["state", {from:"users", to: "dataUsers"}]
            attributes: [{
                "some-id": 123
            }],
            properties: [{
                somePrroerty: 234
            }]
        }];
    }

    dataUsers: UserListData.defaultUsers
}

class DataElement {
    //...
    connectData() {

    }
    disconnectData() {

    }
    refreshConnectedData() {
        this.disconnectData();
        this.connectData();
    }
}
```