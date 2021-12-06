MVP Database Schema (based on minimum requirements)

![db_schema_makersfield](https://user-images.githubusercontent.com/11577850/140792005-f12026a1-dc35-43dc-83d2-57b6ca9933ed.png)

https://dbdiagram.io/d/618961ae02cf5d186b4bd7b8

Users
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer       | not null, pk |
| email          | varchar   | not null, unique      |
| username       | varchar   | not null, unique      |
| hashedPassword | bytea   | not null              |
| createdAt      | timestamp | not null              |
| updatedAt      | timestamp | not null              |

Stories
| column name          | data type | details               |
|----------------------|-----------|-----------------------|
| id                   | integer       | not null, pk |
| storyAuthorId        | integer       | not null, fk |
| storyHeader          | varchar   | not null              |
| storySubHeader       | varchar   | not null              |
| storyHeaderImageUrl | varchar   | not null              |
| storyText            | varchar      | not null              |
| createdAt            | timestamp | not null              |
| updatedAt            | timestamp | not null              |

- storyAuthorId references the Users table.

Comments
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer       | not null, pk |
| storyId         | integer       | not null, fk |
| commentAuthorId | integer   | not null, fk |
| commentBody     | varchar   | not null              |
| createdAt       | timestamp | not null              |
| updatedAt       | timestamp | not null              |

- storyId references the Stories table.
- commentAuthorId references the Users table.