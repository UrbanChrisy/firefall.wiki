# Queries and Indexes

## Indexes
Cloud Firestore ensures query performance by requiring an index for every query. The indexes required for the most basic queries are automatically created for you. As you use and test your app, Cloud Firestore generates error messages that help you create additional indexes your app requires.

This is taken from the Firestore index documentation which can be found [here](https://firebase.google.com/docs/firestore/query-data/indexing).

## Queries
```java
List<Car> cars = fir().load().type(Car.class).filter("year >", 1999).list().now();
List<Car> cars = fir().load().type(Car.class).filter("year >=", 1999).list().now();
List<Car> cars = fir().load().type(Car.class).filter("year !=", 1999).list().now();
List<Car> cars = fir().load().type(Car.class).filter("year in", yearList).list().now();

// No operator means ==
Car car = fir().load().type(Car.class).filter("vin", "123456789").first().now();

//You can also get the raw Firestore query from the Firefall query and do your own filtering.
var query = fir().load().type(Basic.class).filter("year >", 1999).query();
query.orderBy("year");

//You can then supply the Firestore query back to Firefall and it will continue on from where the other query left off.
var firQuery = fir().load().type(Basic.class).query(query);
```

Like Objectify, queries are immutable, so to build them up you will have to reassign the variable.
```java
Query<Car> q = fir().load().type(Car.class);
q = q.filter("vin >", "123456789");
q = q.filter("color", RED);
```

