# Google Firebase and SQLTabs

[SQL Tabs](http://www.sqltabs.com/) supports queries to Google Cloud Firestore NoSQL database.
So you can write your queries using javascript and view the results the similar way as it would be an ordinary table.

First let's connect to the Cloud Firestore. For that you need to get two things: a database URL and a service account file. Go to the Firebase Console, open the project and go to the `Project Settings / Service accounts` tab. You will find the database URL and the button for generating a new service account file in there.

<img src="https://github.com/sasha-alias/sqltabs/wiki/images/firebase_settings.png" width="600">

So now you should be able to connect to your database just by entering the URL into connection string input and pointing to the service file in the appeared dialog:

<img src="https://github.com/sasha-alias/sqltabs/wiki/images/firebase_connection.png" width="600">

After connection is established we can start writing queries. Let's first create a simple collection.
Paste the following script into the SQLTabs and press `Database -> Run Script` or use the corresponding keyboard shortcut:
``` javascript
var citiesRef = collection("cities");

citiesRef.doc("SF").set({
    name: "San Francisco", state: "CA", country: "USA",
    capital: false, population: 860000,
    regions: ["west_coast", "norcal"] });
citiesRef.doc("LA").set({
    name: "Los Angeles", state: "CA", country: "USA",
    capital: false, population: 3900000,
    regions: ["west_coast", "socal"] });
citiesRef.doc("DC").set({
    name: "Washington, D.C.", state: null, country: "USA",
    capital: true, population: 680000,
    regions: ["east_coast"] });
citiesRef.doc("TOK").set({
    name: "Tokyo", state: null, country: "Japan",
    capital: true, population: 9000000,
    regions: ["kanto", "honshu"] });
citiesRef.doc("BJ").set({
    name: "Beijing", state: null, country: "China",
    capital: true, population: 21500000,
    regions: ["jingjinji", "hebei"] });
```


You may notice that this is the script similar to the one from the [official documentation](https://firebase.google.com/docs/firestore/query-data/queries).
We just don't need to refer to `db` object as SQLTabs uses always current database connection for scripts execution.
Anyway, yet you will see nothing in the output window.
In order to see the data you can use the `select` method of the `collection` class:

``` javascript
collection('cities').select();
```


This way you will see the documents IDs and the content in JSON format.

<img src="https://github.com/sasha-alias/sqltabs/wiki/images/firebase_select_1.png" width="600">



Also you can select the particular fields of the documents and apply some filtering:

``` javascript
collection("cities")
    .where('state', '==', 'CA')
    .select('name', 'country', 'state', 'population');
```

<img src="https://github.com/sasha-alias/sqltabs/wiki/images/firebase_select_2.png" width="600">


If you found a bug or have an idea for improvement, please don't hesitate to file an issue at [github](https://github.com/sasha-alias/sqltabs/issues)