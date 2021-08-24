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
| quiz_id | integer | NOT NULL | FK |
| name | string | NULL | |
| quiz_directory_id| integer | NOT NULL | FK |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |

## Quiz 🗒
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| title | string | NOT NULL | |
| user_id | integer | NOT NULL | FK |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |

### SQLAlchemy Associations
- a `Quiz` has many `Quiz_Card`  


## Quiz_Card
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| card_number| integer| NOT NULL | |
| question | string | NOT NULL| |
| users_answer_mc| string | NULL| |
| question | string | NULL| |
| user_id | integer | NOT NULL | FK |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |
- a `Quiz` has many `Quiz_Card_Multiple_Choice`  

## Quiz_Card_Multiple_Choice
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| choices | string | NULL | |
| correct_answer| boolean | NOT NULL | |
| quiz_card_id | integer | NOT NULL | FK |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |

### SQLAlchemy Associations
- a `Quiz_Card_Multiple_Choice` belongs to a `Quiz_Card`. 



## Quiz_Card_Active_Recall
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| answer | string | NULL | |
| correct_answer| boolean | NOT NULL | |
| quiz_card_id | integer | NOT NULL | FK |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |

### SQLAlchemy Associations
- a `Quiz_Card_Multiple_Choice` belongs to a `Quiz_Card`. 

## User_ans
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| card_number| integer| NOT NULL | |
| question | string | NOT NULL| |
| users_answer_mc| string | NULL| |
| question | string | NULL| |
| user_id | integer | NOT NULL | FK |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |
- a `Quiz` has many `Quiz_Card_Multiple_Choice`  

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


