MVP Database Schema (based on minimum requirements)

Users
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer       | not null, pk |
| username           | varchar   | not null              |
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