# Introduction

Dexter is bundled with two different ways of accessing and storing data. Through these methods you will be able to access and store data. They include storing data in JSON files and databases.

### Differences between storage methods

**JSON configuration files** are used if you need read-only storage that is easy to access and manually update, and are configurations that are constant (that is, they do not change) or are server specific.

**Database files** are used for long term storage and are both readable and writable. These databases should not matter if they are empty and entries should be automatically generated and deleted by code. They should not have any manual aspects to them that would not otherwise be able to be done without programming them in per instance. It is very difficult to change these databases once in production, and will require excessive downtime compared to JSON configuration files.

Due to these different types of storage, you may find that one fits your purpose more than the other. It is vital that you know which form of storage suits the needs for what you intend to do the best. If in doubt, always feel free to inquire!

### Further Reading

Now that you've read the introduction into data storage, we recommend you read our [Creating Your First JSON Configuration](https://github.com/Frostrix/Dexter/wiki/Creating-Your-First-JSON-Configuration) and our [Creating Your First Database](https://github.com/Frostrix/Dexter/wiki/Creating-Your-First-Database) tutorials.