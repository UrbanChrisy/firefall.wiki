# Introduction to Firefall
Firefall works slightly differently to Objectify. Where as Objectify has Keys and Refs which are essentially the same thing but refs can load the entity directly from the datastore. Firefall only has the Ref type. Because the underlying Firestore SDK doesn't really handle things such as keys as they are called DocumentReference(s). Docs on this can be found [here](https://cloud.google.com/firestore/docs/). Id recommend you learn the basic of Firestore before using this library.

## Also please note that Firefall is still in active development. So any features and API are subject to change.
Also if you find any bugs or need something that isn't currently available please submit a PR as a feature request the best describe it.

There may be some information here which is directly taken from the Objectify Wiki/Docs for simplicity. So I would like to thank all who worked on [Objectify](https://github.com/objectify/objectify) for an amazing library and inspiring me to build Firefall.

Throughout code examples I will be using [Lombok](https://projectlombok.org/) to automatically generate getters and setters for my code. Feel free to have a look at these also. If you are not using Lombok make sure to create your getters and setters manually etc.


## Overview
This is a quick tour of what using Firefall looks like, intended to give you a taste of the framework. Full explanations can be found later in the documentation.

### Defining Entities


If you are familiar with Firestore entities are called documents, and to get an entity you use a document reference. So the Id of each entity is not stored on the entity/document itself. So when we load from the Firestore we need to append the Id to the entity from the document reference. Thats where the HasId comes in, to define an entity that we can get the Id from in Firefull. As this defines a String as an id. Have a look into HasId if you are still a little confused.

Ids are always strings, and are always generated for you if not set. If you define a new entity wit ha custom Id that will also work too.

```java

import lombok.Data;
import nz.co.delacour.firefull.core.HasId;

@Data
public class User extends HasId<User> {

    private String email;
    private String name;
    
    public User() {
        super(User.class);
    }

}

```
 