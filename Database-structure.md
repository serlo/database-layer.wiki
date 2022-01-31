# Uuid
Every element becomes a uuid. This uuid is used in the other tables as id.

```sql
select * from uuid where id = 1495;
+------+---------+---------------+
| id   | trashed | discriminator |
+------+---------+---------------+
| 1495 |       0 | entity        |
+------+---------+---------------+

select id from entity where id = 1495;
+------+
| id   |
+------+
| 1495 |
+------+

# Possible tables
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

# Entity Revision
Entities can have revisions. Author_id points to an element the user table and repository_id to an entity. 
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
Note: The `current_revision_id` at the `entity` table points to the most recent active revision.

# Entity Revision Fields
The data of an entity revision are in the entity_revision_field. For example:

```sql
+----+---------+--------------------+------------------------------------------------------------------------------------------...--+
| id | field   | entity_revision_id | value                                                                                         |    
+----+---------+--------------------+-------------------------------------------------------------------------------------------...-+
|  1 | title   |               1495 | Addition                                                                                      |
|  2 | content |               1495 | [[{"col":24,"content":"Die **Addition**, umgangssprachlich auch **Plus-Rechnen** genannt, ... |
+----+---------+--------------------+-------------------------------------------------------------------------------------------...-+
```
See https://de.serlo.org/mathe/1495/addition