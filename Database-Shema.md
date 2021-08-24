# Database Schema

## Users 👤 
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| username | string | NOT NULL | |
| email | string | NOT NULL, UNIQUE | |
| hashed_password | string | NOT NULL | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |

## Quiz Directory 📁
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| quiz | string | NULL | |
| name | string | NULL | |
| quiz_directory_id| integer | NOT NULL | FK |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |

## Quiz 🗒
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| title | string | NULL | |
| name | string | NULL | |
| user_id | integer | NOT NULL | FK |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |

### SQLAlchemy Associations
- a `Quiz` has `Quiz_Questions`  


## Quiz_Question
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| title | string | NULL | |
| name | string | NULL | |
| user_id | integer | NOT NULL | FK |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |

### SQLAlchemy Associations
- a `Quiz_Questions` belongs to a `Quiz`. 


## Follows 🤝
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| user_id_follow_owner | integer | NOT NULL | FK | 
| user_id_follower | integer | NOT NULL | FK | 

## Likes 👍 
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| user_id | integer | NOT NULL | FK |
| recipe_id | integer | NOT NULL | FK |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |


