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

