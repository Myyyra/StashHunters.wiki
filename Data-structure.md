We decided to use Firebase Realtime Database to store the data of stashes and users. Realtime database is a cloud-hosted NoSQL database. Data is stored as JSON and synchronized in realtime to every connected client, so you will automatically receive updates with the newest data. Check Firebase's own documentation of the Realtime database for further information: https://firebase.google.com/docs/database.

#### Data to be stored

The created stashes naturally need to be stored in the database. Stashes need several attributes so that the map and the statistics will operate correctly. We also need to store data of the created user accounts. Firebase Authentication will store automatically all the data required for user authentication, but in order to keep score of the hidden and found stashes, we also need to store some user information to the database. From the table below you can see all the attributes needed for stashes and users.

| Key | Value description and purpose |
| --- | --- |
| title |  |
| description |  |
| latitude and longitude |  |
| owner |  |
| key |  |
| photoURL |  |
| created  |
| disabled |  |
| circleLat and circleLong |  |


#### An example of the data structure:

```{
    "stashes": {
        "id": {
            "title": "Statue of Aleksis Kivi",
            "description": "This statue was designed by Wäinö Aaltonen in 1938.",
            "latitude": "60.1018051",
            "longitude": "24.5638081",
            "owner": "SimeoN",
            "key": "<stash_id>",
            "photoURL": "<storage_location_in_database>",
            "created": "Mon May 03 2021 17:26:45 GMT+0300 (EEST)",
            "disabled": "false",
            "circleLat": "60.2847841",
            "circleLong": "24.9611542"
        }
    },
    "users": {
        "uid": {
            "username": "SimeoN",
            "foundStashes": {
                "id": {
                    "title": "Kiasma",
                    "description": "The museum of modern art",
                    "latitude": "60.132458",
                    "longitude": "24.596544",
                    "owner": "Hunter123",
                    "key": "<stash_id>",
                    "photoURL": "<storage_location_in_database>",
                    "created": "Tue May 04 2021 12:12:40 GMT+0300 (EEST)",
                    "disabled": "false",
                    "circleLat": "60.2847841",
                    "circleLong": "24.9611542"
                }
            }
        }
    }
}
```

Text continues