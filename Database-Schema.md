![TasteBuds (2)](https://user-images.githubusercontent.com/90806109/165855091-d0dd8209-3e83-49bd-b135-07109f2b16f0.png)

### `Users`
| Column Name  | Column Type | Constraints |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, not null |
| email  | string  | not null, unique |
| hashed_password  | string  | not null |
| profile_pic  | string  | not null |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |


### `Groups`
| Column Name  | Column Type | Constraints |
| ------------- | ------------- | ------------- |
| id | integer | primary key, not null |
| name | string | not null |
| description | string | not null |
| background_img | string | not null |
| location | string | not null |
| owner_id | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |


### `Events`
| Column Name  | Column Type | Constraints |
| ------------- | ------------- | ------------- |
| id | integer | primary key, not null |
| title | string | not null |
| description | string | not null |
| location | string | not null |
| group_id | integer | not null |
| owner_id | integer | not null |
| date | datetime | not null |
| background_img | string | not null |
| created_at | datetime  | not null  |
| updated_at | datetime  | not null  |

### `Users_In_Groups`
| Column Name  | Column Type | Constraints |
| ------------- | ------------- | ------------- |
| user_id | integer | not null |
| group_id | integer | not null |


### `Users_Attending_Events`
| Column Name  | Column Type | Constraints |
| ------------- | ------------- | ------------- |
| user_id | integer | not null |
| event_id | integer | not null |

