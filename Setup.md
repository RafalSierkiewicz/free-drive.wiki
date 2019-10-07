Project is written with usage of Java and Spring with some database. As database at the beginning will serve some NoSQL (probably MongoDb) which is going be to replaced with some relational database.

Requirements to use and write on our repo:
* Intellij Idea (Community or Pro)
* With following plugins installed: "Save actions" [How to install plugin?](https://www.jetbrains.com/help/idea/managing-plugins.html)
* MongoDB installed as described [mongo_db_installation](https://docs.mongodb.com/manual/administration/install-community/)
* Configure mongo [windows_config](https://docs.mongodb.com/v3.2/tutorial/install-mongodb-on-windows/)

Mongo db setup, based on Ubuntu system (paste following commands):
- `sudo service mongod start`
- `mongo`
- `use open_drive`
- `db.createUser(
{
user: "open_drive_dev",
pwd: "open_drive_pass",
roles: [
{role: "readWrite", db: "open_drive"}
]
}
)`