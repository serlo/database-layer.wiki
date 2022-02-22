# Instance and Language
Table `instance` store data about the subdomains (like https://*de*.serlo.org or https://*es*.serlo.org), while the `language` table has info about language of the instances. 
```sql
SELECT * FROM instance LIMIT 1;
+----+-------------+---------+-----------+
| id | language_id | name    | subdomain |
+----+-------------+---------+-----------+
|  1 |           1 | Deutsch | de        |
+----+-------------+---------+-----------+
```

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
```
Notice the jumping ids in user and term_taxonomy. They correspond to the order in table uuid.

These are possible tables mutatis mutandis to which uuid refers:
```sql
SELECT DISTINCT discriminator FROM uuid;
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
Entities have revisions. These are like versions in a document.  
author_id points to an element in the user table and repository_id to an entity. 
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
 
```sql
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

# Event
There are those types of events:
```sql
SELECT id, name FROM event;
+----+-----------------------------+
| id | name                        |
+----+-----------------------------+
| 14 | discussion/comment/archive  |
|  9 | discussion/comment/create   |
|  8 | discussion/create           |
| 16 | discussion/restore          |
|  4 | entity/create               |
|  7 | entity/link/create          |
| 18 | entity/link/remove          |
|  5 | entity/revision/add         |
|  6 | entity/revision/checkout    |
| 11 | entity/revision/reject      |
|  3 | license/object/set          |
|  1 | taxonomy/term/associate     |
|  2 | taxonomy/term/create        |
| 17 | taxonomy/term/dissociate    |
| 15 | taxonomy/term/parent/change |
| 12 | taxonomy/term/update        |
| 13 | uuid/restore                |
| 10 | uuid/trash                  |
+----+-----------------------------+
```

## Event Logs
The actual events are stored in `event_log` table, in which the `event_id` column points to the `event` table, `actor_id` to an user in `user` table.
```sql
SELECT log.id, log.actor_id, user.username AS actor_name, log.event_id, event.name AS event_name, uuid.discriminator AS uuid_type FROM event_log log  
LEFT JOIN user ON log.actor_id = user.id LEFT JOIN event ON event.id = event_id LEFT JOIN uuid ON uuid.id = log.uuid_id ORDER BY log.id limit 1;
+----+----------+------------+----------+-------------------------+--------------+
| id | actor_id | actor_name | event_id | event_name              | uuid_type    |
+----+----------+------------+----------+-------------------------+--------------+
|  1 |        6 | 12297c72   |        1 | taxonomy/term/associate | taxonomyTerm |
+----+----------+------------+----------+-------------------------+--------------+

```

## Event Parameters
Events can have additional information, that is stored in `event_parameter` table.
```sql
SELECT ep.id, log_id, name_id, name AS param_name, epu.uuid_id, uuid.discriminator AS uuid_type FROM event_parameter ep  
JOIN event_parameter_name epn ON name_id = epn.id JOIN event_parameter_uuid epu ON ep.id = epu.event_parameter_id  
JOIN uuid ON epu.uuid_id = uuid.id limit 1;
+----+--------+---------+------------+---------+-----------+
| id | log_id | name_id | param_name | uuid_id | uuid_type |
+----+--------+---------+------------+---------+-----------+
|  1 |      1 |       1 | object     |    1199 | blogPost  |
+----+--------+---------+------------+---------+-----------+
```
These are possible keys...
```sql
SELECT * FROM event_parameter_name;
+----+------------+
| id | name       |
+----+------------+
|  1 | object     |
|  2 | repository |
|  3 | parent     |
|  4 | on         |
|  5 | discussion |
|  6 | reason     |
|  7 | from       |
|  8 | to         |
+----+------------+
```
... that are linked to a) elements in the uuid table according to `event_parameter_uuid` table (like the query example above), and/or b) data in the `event_parameter_string` table (like event parameters of key 'reason').

# Page
These are extra pages in the site. Example: https://de.serlo.org/21413/geschichte.

## Page Revisions
These are versions of the page.
```sql
SELECT * FROM page_revision where page_repository_id = 16256 LIMIT 2;
+-------+-----------+--------------------+----------+------------------...-+---------------------+---------+
| id    | author_id | page_repository_id | title    | content              | date                | trashed |
+-------+-----------+--------------------+----------+------------------...-+---------------------+---------+
| 16258 |        10 |              16256 | Das Team | [[{"col":24,"cont... | 2014-03-07 00:28:09 |       0 |
| 16278 |        10 |              16256 | Das Team | [[{"col":24,"cont... | 2014-03-07 09:41:40 |       0 |
+-------+-----------+--------------------+----------+----------------------+---------------------+---------+
```