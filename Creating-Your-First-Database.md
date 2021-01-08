# Introduction

For long term read/write storage, Dexter uses SQLite databases. Each database class has a database attached to it. These databases are created dynamically based on the objects that you set them to through a framework called EntityFramework Core. This is a framework that turns database connections and queries into a more modern, object oriented form of programmatically managing data. It is recommended for further reading if you wish to create databases in EntityFramework that you read over [Microsoft's documentation for the framework](https://docs.microsoft.com/en-us/ef/core/).

## Scripting the database file

Entity Framework databases, often referred to as models, is how you access data. A model is made up of entity classes and a context object that represents a session with the database. In Dexter, these databases extend the inbuild `Database` class - although you'll find this class referred to as `DbContext` in the official documentation.

Each database is put in a folder of the type of database it is inside the `Databases` directory. These categories of databases both contain the model and the entities related to it and thus are plural (e.g. Cooldowns, Configurations, Infractions).

The name of the database should be the name of the category in its singular form, followed by `DB`. For example, the `Configurations` folder should have a model class in it called `ConfigurationDB`. This `ConfigurationDB` *must* extend `Database` for it to be reflexively loaded up.

Inside the database model you can have helper methods that interface with the database. Entities should not have these methods attached to them.

To create a new table in this database, you can simply use the `DbSet` class of the type of entity you wish the table to be of. **These should have public getters and setters so that it can be recognized by the dependency injection utility.**

### Example of a database class

Bellow is an example of a database class model. It doesn't include any helper methods.

```cs
using Dexter.Abstractions;
using Microsoft.EntityFrameworkCore;

namespace Dexter.Databases.Configurations {

    /// <summary>
    /// The ConfigurationDB contains a set of configurations of whether a module has been enabled or disabled.
    /// </summary>
    
    public class ConfigurationDB : Database {

        /// <summary>
        /// A table of the configurations of the modules in the ConfigurationDB database.
        /// </summary>
        
        public DbSet<Configuration> Configurations { get; set; }

    }

}
```

Take note that:

- The class is in the namespace as its folder is called.
- The class extends the `Database` abstract class, which we use to load up the database. This class is located in `Dexter.Abstractions`, hence the import.
- We have a table inside this database called Configurations. Usually the name of the table is the plural form of its entity class, however; this name may change based on its purpose. This table is declared by being a `public DbSet<TYPE>`, with the type being the entity class, and *must* have both a public getter and setter.

## Scripting the entity

In Entity Framework, each generated based on an entity. An entity is the row of data that a table may have. The entity class is located in the same namespace and folder as its database model.

Each entity must have a key it uses to uniquely identify itself. This key should be *the most common way* that you query this entry with, and **must** be unique per entity, otherwise you will run into the common *another instance of this entity is already being tracked* exception. **Each entry must have a key attached to it**. Although keyless databases do exist in the specification, they lack many features. Hence, you should always have a field that is unique and will be the key of the entry.

Each property of this entry should just be defined as a normal public variable **with public getters and setters attached to it**. The unique key of the database can be specified by using the `[Key]` data annotation.

### Example of an entity class

```cs
using Dexter.Enums;
using System.ComponentModel.DataAnnotations;

namespace Dexter.Databases.FunTopics {

    /// <summary>
    /// The FunTopic class contains information on a topic, including the suggestor's ID and the question proposed.
    /// </summary>
    
    public class FunTopic {

        /// <summary>
        /// The TOPIC ID field is the KEY of the database. It is what is used to delete the topic from the database.
        /// </summary>
        
        [Key]

        public int TopicID { get; set; }

        /// <summary>
        /// The PROPOSER ID field specifies the person who has proposed the topic to the bot.
        /// </summary>
        
        public ulong ProposerID { get; set; }

        /// <summary>
        /// The TOPIC field specifies the topic that will be printed once the command has run.
        /// </summary>
        
        public string Topic { get; set; }

        /// <summary>
        /// The EntryType specifies whether this topic has been added or removed.
        /// </summary>
        
        public EntryType EntryType { get; set; }

    }

}
```

Take note that:
- This class does not need to extend upon anything.
- Each and every variable you wish to have in the table must have public getters and setters attached to it.
- The key of the database must be specified, and uses the `[Key]` attribute.
- Entities can type read enums (as these are cast to ints), but can not type read any other classes. This includes dictionaries and lists. If you wish to store classes in databases like these, it is highly recommended you **deserialize the data you wish to store in JSON, and to serialize this data back up when you need it** as this data will be stored in a string.

## Interfacing with databases

Entity Framework is very simple in how you interface with an SQLite database, as is very high-level. This section will be split into four categories: creating, accessing, modifying and deleting entities.

### Creating entities

Entities can easily be created and added to and from a database by running the `Add` method on the DbSet you wish to add the entity to.

For example, the `InfractionsDB` has a table called `Infractions`, consisting of `Infraction` entities. To add a new entity to this database, you simply initialize it like a standard class, and parse this class into the table through the `Add` method. The code for this example would be as follows:

`InfractionsDB.Infractions.Add(new Infraction() { Variable1 = "", Variable1 = "" });`

Note: you can initialize the variables in this class by either using `Infraction.Variable1 = ""` or by using squiggle brackets afterwards and directly initializing in when you create the class.

### Accessing entities

