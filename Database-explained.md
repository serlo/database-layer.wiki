# Uuid
The uuid table holds ids that are used in other tables as id.

```sql
select * from uuid limit 6;
+----+---------+---------------+
| id | trashed | discriminator |
+----+---------+---------------+
|  1 |       0 | user          |
|  2 |       0 | user          |
|  3 |       0 | taxonomyTerm  |
|  4 |       0 | page          |
|  5 |       0 | taxonomyTerm  |
|  6 |       0 | user          |
+----+---------+---------------+

select id, email, username from user limit 3;
+----+--------------------+----------+
| id | email              | username |
+----+--------------------+----------+
|  1 | example@bla.com    | admin    |
|  2 | 12297912@localhost | 1229793e |
|  6 | 12297c59@localhost | 12297c72 |
+----+--------------------+----------+

select id, taxonomy_id, term_id from term_taxonomy limit 2;
+----+-------------+---------+
| id | taxonomy_id | term_id |
+----+-------------+---------+
|  3 |           1 |       1 |
|  5 |           3 |       3 |
+----+-------------+---------+
# Notice the jumping ids in user and term_taxonomy. They correspond to the order in table uuid.

# Possible tables mutatis mutandis to which uuid refers
select distinct discriminator from uuid;
+----------------+
| discriminator  |
+----------------+
| attachment     |
| blogPost       |
| comment        |
| entity         |
| entityRevision |
| page           |
| pageRevision   |
| taxonomyTerm   |
| user           |
+----------------+

```

# Entity

Entity comprises the following types:
```sql
select distinct name as type_name from type join entity on type.id = entity.type_id;
+-----------------------------------------+
| type_name                               |
+-----------------------------------------+
| applet                                  |
| article                                 |
| course                                  |
| course-page                             |
| event                                   |
| grouped-text-exercise                   |
| input-string-normalized-match-challenge |
| math-puzzle                             |
| multiple-choice-right-answer            |
| single-choice-right-answer              |
| single-choice-wrong-answer              |
| text-exercise                           |
| text-exercise-group                     |
| text-hint                               |
| text-solution                           |
| video                                   |
+-----------------------------------------+
```

## Entity Revision
Entities have revisions. author_id points to an element in the user table and repository_id to an entity. 
```sql
 select id, author_id, repository_id from entity_revision limit 5;
+------+-----------+---------------+
| id   | author_id | repository_id |
+------+-----------+---------------+
| 1496 |         6 |          1495 |
| 1498 |         6 |          1497 |
| 1500 |         6 |          1499 |
| 1502 |         6 |          1501 |
| 1504 |         6 |          1503 |
+------+-----------+---------------+
```
Note: The `current_revision_id` at the `entity` table points to the active ("checked out") revision.

## Entity Revision Fields
The data of an entity revision are in the `entity_revision_field` table. For example:

```sql
select * from entity_revision_field where entity_revision_id = 1496;
+----+---------+--------------------+------------------------------------------------------------------------------------------...--+
| id | field   | entity_revision_id | value                                                                                         |    
+----+---------+--------------------+-------------------------------------------------------------------------------------------...-+
|  1 | title   |               1496 | Addition                                                                                      |
|  2 | content |               1496 | [[{"col":24,"content":"Die **Addition**, umgangssprachlich auch **Plus-Rechnen** genannt, ... |
+----+---------+--------------------+-------------------------------------------------------------------------------------------...-+
```
See https://de.serlo.org/mathe/1495/addition (uuid 1496 is an entity revision of uuid 1495)

# Subscription
User can subscribe to certain elements in order to receive notifications in case of updates.
At `subscription` table the column `notify_mailman` determines if user are going to receive emails.
 
```
select * from subscription order by id desc limit 5;
+------+---------+---------+----------------+---------------------+
| id   | uuid_id | user_id | notify_mailman | date                |
+------+---------+---------+----------------+---------------------+
| 9478 |   35624 |       6 |              1 | 2022-02-02 14:34:45 |
| 9477 |   35564 |       1 |              1 | 2020-01-28 19:39:44 |
| 9476 |   35551 |       1 |              1 | 2019-12-02 21:33:30 |
| 9475 |    9561 |       1 |              1 | 2019-12-02 11:46:13 |
| 9474 |   35547 |       1 |              1 | 2019-12-01 20:30:08 |
+------+---------+---------+----------------+---------------------+
```
Notice that:
- when you subscribe to an Entity Revision, you subscribe also to the Entity itself.
- when you subscribe to a Comment Thread, you subscribe also to the Comment itself.
