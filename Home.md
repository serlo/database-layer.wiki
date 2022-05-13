# Wiki of Database Layer of serlo.org

_If you want to understand the database structure, go [here](https://github.com/serlo/serlo.org-database-layer/wiki/Database-explained)._

## Basics
The Database Layer is, as the name indicates, a layer between the API and the database.  
Its main purpose is to store data to and retrieve it from the database.  
Serlo's DB Layer is written in [Rust](https://doc.rust-lang.org/book/) using the popular web server framework [actix](https://actix.rs/) for handling the requests and [sqlx](https://github.com/launchbadge/sqlx) for communicating with a MySQL database. It also uses extensively [serde.rs](https://serde.rs/).

## Overview
As in every Rust app, it begins in [main.rs](https://github.com/serlo/serlo.org-database-layer/blob/main/server/src/main.rs), where the app is configured and started. Differently to usual web servers and inspired by GraphQL, the DB layer has just [one "relevant" endpoint](https://github.com/serlo/serlo.org-database-layer/blob/main/server/src/routes.rs#L17).  
Each payload it receives should conform one of the supported [messages](https://github.com/serlo/serlo.org-database-layer/blob/main/server/src/message.rs#L26). For example, a payload about the Serlo's uuids should have the fields "type" and "payload", like
```json
{
  "type": "UuidQuery",
  "payload": {
    "id": 1
  }
}
```
If we had wrongly written instead of 'UuidQuery' 'IdQuery' or instead of 'id' 'uuid' we would have gotten `Json deserialize error: data did not match any variant of untagged enum Message`.  
Once the payload is correct, it calls the corresponding method which in turn gives back a response that is going to be translated into a actix http response.


TODO:
- [ ] explain how it connects to the database
- [ ] explain operation
- [ ] give one example in more details
- [ ] explain events
- [ ] note on the custom datetime




