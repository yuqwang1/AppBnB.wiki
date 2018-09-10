Database Schema

**users**

| column name | data type | details                    |
| --- | --- | --- |
| id          | integer    | not null, primary key      |
| username    | string | not null, indexed|
| email| string | not null, indexed, unique|
| img_url| string | not null|
| password_digest| string| not null|
| session_token| string| not null, indexed, unique|
| booking_id| integer| |
| created_at| datetime| not null|
| updated_at| datetime| not null|
* index on username, unique: true
* index on session_token, unique: true

**spots**

| column name | data type | details                    |
| --- | --- | --- |
| id     | integer    | not null, primary key      |
| title| string| not null|
| details| text| not null|
| host_id| integer| not null|
| spot_type| string| not null|
| location| string| not null|
| cost| integer| not null|
| guests| integer| not null|
| img_url| string| not null|
| bedrooms| integer| not null, default: 1|
| beds| integer| not null, default: 1|
| bath| integer| not null, default: 1|
| booking_id| integer| |
| review_id| integer| |
| created_at| datetime| not null|
| updated_at| datetime| not null|
* index on host_id
* index on title, unique: true

**bookings** 

| column name | data type | details                    |
| --- | --- | --- |
| id     | integer    | not null, primary key      |
|spot_id| integer | not null, foreign key|
|user_id| integer| not null, foreign key|
|check_in| datetime| not null|
|check_out| datetime| not null|
* index on [user_id, spot_id]

**reviews**

| column name | data type | details                    |
| --- | --- | --- |
| id     | integer    | not null, primary key      |
| comment| string | not null|
| rating| integer| not null|
| user_id| integer| not null, foreign key|
| spot_id| integer| not null, foreign key|
| created_at| datetime| not null|
| updated_at| datetime| not null|
* index on [user_id, spot_id]