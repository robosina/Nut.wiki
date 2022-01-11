# Introduction
Here is a brief introduction to the Nut library. We'll learn the following sections in this wiki (the following sections will be updated as soon as possible.)
1. Learn how to create Nut classes from your databases.
2. How to insert new values into the database.
3. What you need to do to update values.
4. How to update a table based on query results.

# Important note
First of all, it is recommended to use the dev branch.
```
git clone https://github.com/HamedMasafi/Nut.git --recursive
cd Nut
git checkout dev
```
# Learn how to create Nut classes from your databases.

The first question you may have is how do I convert my database into Nut format. The database can either be manually converted into classes, or you could use [THIS TOOL](https://github.com/martonmiklos/nut_codegen) to create **Nut classes** from database tables (note that the tool only supports **Mysql**_[As it is not working right now, we recommend manually creating your classes.]_). Let us visualize a conversion procedure. Assume you have the following database. There is only one table in the database, which is called `Person`.

| field of the table/Properties |     Type    |      Not Null      |     Primary Key    |   Auto Increament  | Unique |
|:-----------------------------:|:-----------:|:------------------:|:------------------:|:------------------:|:------:|
|               `id`             |   INTEGER   |                    | :heavy_check_mark: | :heavy_check_mark: |        |
|              `name`             | VARCHAR(50) | :heavy_check_mark: |         :x:        |         :x:        |   :x:  |
|            `lastname`           | VARCHAR(50) | :heavy_check_mark: |         :x:        |         :x:        |   :x:  |

There are three fields in the `Person` table: `id`, `name`, and `lastname`. The next step is to create a person class based on the above information.

```c++
 class Person : public Nut::Table
{
    Q_OBJECT

    NUT_PRIMARY_AUTO_INCREMENT(id)
    NUT_DECLARE_FIELD(int, id, id, setId)

    NUT_NOT_NULL(name)
    NUT_LEN(name, 50)
    NUT_DECLARE_FIELD(QString, name, name, setName)

    NUT_NOT_NULL(lastname)
    NUT_LEN(lastname, 50)
    NUT_DECLARE_FIELD(QString, lastname, lastname, setLastname)
}
```
`Person` table inherits from `Nut::Table` class. Therefore, in order to create any database table, you need to inherit from `Nut::Table`. Up until now, we have only created a table, and we do not have any database. Don't worry; we will show you how to add the `Person` table to the database and thus obtain a database.

The following similarities can be found between C++ code and the database.

| Macro                         | Description                                     |
| ----------------------------- |:------------------------------------------------|
| NUT_PRIMARY_KEY(x)            | The field *x* is primary key                    |
| NUT_AUTO_INCREMENT(x)         | The field *x* is auto increment                 |
| NUT_PRIMARY_AUTO_INCREMENT(x) | The field *x* is primary key and auto increment |
| NUT_NOT_NULL(x)                  | The field *x* can't be null                     |

**NOTE** If a table already exists in the database or if there is data in it, then Nut will not create a new table or erase your data, but if that table is not in your database then Nut will create it for you(or even create a database)

# SQL operation
We will assume throughout this section that our database has the following Tables(Each row represents a table with its associated fields.)
|  **Tables**  | 1st field | 2nd field | 3rd field | 4th field | 5th field | 6th field |
|:--------:|:---------:|:---------:|:---------:|:---------:|:---------:|:---------:|
|   **Users** :red_circle:  |     id    |  username |  password |     -     |     -     |     -     |
|   **Posts** :yellow_circle: |     id    |   title   |  saveDate |    body   |  isPublic |     -     |
| **Comments** |     id    |  message  |  saveDate |   point   |   postId:yellow_circle:  |  authorId:red_circle: |
|  **Scores**  |     id    |   score   |   postId:yellow_circle:  |  authorId:red_circle: |     -     |     -     |


## Execute a query on the Table
---
### Retrieve all data from the Table
```c++
auto posts = db.posts()->query()->toList();
```
equaivalent to: `select * from Posts where 1`

---
### Query for a particular condition
```c++
auto postId = 2; //The ID of the post that you wish to query
auto posts = db.posts()->query()
    ->where(Post::idField() == postId) 
    ->toList();
// now posts is a QList<Post*> contain all posts in
//  database that has id equal to postId variable
auto post = q->first();
// post is first row in database that its id is equal to postId
```
equaivalent to: `select * from Posts where postId=2`

---

# modifying so many rows using transaction

# bulk insert
INSERT operations in SQL can be very time-consuming. There are several ways to handle this difficulty. Fortunately, the Nut library supports bulk insertion, which is one of the options. The bulk insertion feature in Nut allows us to insert multiple rows at once. let's imagine we are writing a `dictionary` database (`word` :arrow_right: `mean`) and want to use bulkinsert.

There are two fields for this example(The id field in this case will be filled in automatically, so you don't have to worry about it):
| field of the table/Properties |   Type  |      Not Null      |
|:-----------------------------:|:-------:|:------------------:|
|             `word`            | VARCHAR | :heavy_check_mark: |
|           `mean`           | VARCHAR | :heavy_check_mark: |

We know that the database class is going to be as follows

```c++
class Dict : public Nut::Table {
  Q_OBJECT

  NUT_PRIMARY_AUTO_INCREMENT(id)
  NUT_NOT_NULL(id)
  NUT_DECLARE_FIELD(int, id, id, setId)

  NUT_NOT_NULL(word)
  NUT_DECLARE_FIELD(QString, word, word, setWord)

  NUT_NOT_NULL(mean)
  NUT_DECLARE_FIELD(QString, mean, mean, setMean)

 public:
  Q_INVOKABLE Dict(QObject* parent = nullptr);
};
```
Here is the code for bulk insertion:
```c++
auto bulkInserter = db->dict()->bulkInserter();
bulkInserter->setFields(Dict::wordField() | Dict::meanField());

for (auto i = 0; i < 100; i++) {
    auto word = getWord();       //get a word
    auto meaning = getMeaning(); //get a meaning
    bulkInserter->insert({word, meaning});
}

bulkInserter->apply();

```


