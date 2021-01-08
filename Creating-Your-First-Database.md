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

Entities can easily be created and added to a database by running the `Add` method on the `DbSet` you wish to add the entity to.

For example, the `InfractionsDB` has a table called `Infractions`, consisting of `Infraction` entities. To add a new entity to this database, you simply initialize it like a standard class, and parse this class into the table through the `Add` method. The code for this example would be as follows:

`InfractionsDB.Infractions.Add(new Infraction() { Variable1 = "", Variable1 = "" });`

Note: you can initialize the variables in this class by either using `Infraction.Variable1 = ""` or by using squiggle brackets afterwards and directly initializing in when you create the class.

**After you modify a table, whether that being adding, removing or modifying an entity, you must save it by using ``InfractionsDB.SaveChanges();`, else you may run into issues with the entry not being in the database if you try access it at a later time.**

### Accessing entities

Entity Framework Core uses Language-Integrated Query (LINQ) to query data from the database. LINQ allows you to use C# (or your .NET language of choice) to write strongly typed queries. It uses your derived context and entity classes to reference database objects. EF Core passes a representation of the LINQ query to the database provider. Database providers in turn translate it to database-specific query language (for example, SQL for a relational database). Queries are always executed against the database even if the entities returned in the result already exist in the context.

For more information about LINQ, please visit [Microsoft's documentation](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/linq/basic-linq-query-operations) as they provide in depth information into the structure of LINQ and how it works.

For example, the following is a valid LINQ query for the `CustomCommandsDB`:

`CustomCommandsDB.CustomCommands.AsQueryable().Where(CustomCMD => CustomCMD.Alias.Contains(Name)).ToArray();`

Note that, unless you wish to await this query, it is recommended you use the *AsQueryable* method, as these databases implement both Async and Query.

To directly get an entity based on its key, you are able to use the `Find` method. **This is recommended if you know the key of the entity.**

`CustomCommands.Find(Name);`

Note that in these examples, the name of the custom command is the key of the database, and if we are unable to find the command by name we then are able to loop through all the command aliases to find a match.

### Modifying entities

To modify a property of an entity, you simply modify it like you would any class.

For example, to change the state of a proposal you'd use `Proposal.ProposalStatus = ProposalStatus.Suggested`.

You can get properties of an entity by the same convention.

This is the main advantage of using Entity Framework, it translates the SQLite data into a manageable entity which can easily be used within C#.

**Reminder, when modifying a field of the entity you must run `SaveChanges()` on the database once you have finished modifying the entity.**

## Removing entities

Entities can easily be removed from a database by running the `Remove` method on the DbSet you wish to add the entity to.

The remove method takes in the entity you wish to remove from the database.

For example, if your entity is `Topic` and you want to remove it from the `Topics` table in the `TopicDB` database, you would use-

`TopicDB.Topics.Remove(Topic);`

**Reminder:** you must *save* the database after you've finished modifying it by using `SaveChanges();`
