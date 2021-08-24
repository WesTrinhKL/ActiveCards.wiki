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

## Category 📁
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| user_id | integer | NOT NULL | FK |
| name | string | NOT NULL | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |
- a `Category ` belongs to `user_id`  

## Quiz_Directory 📁
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| user_id | integer | NOT NULL | FK |
| name | string | NULL | |
| category_id| integer | NOT NULL | FK |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |
- a `Quiz_Directory` belongs to `category_id`  
- a `Quiz_Directory` belongs to `user_id`  

## Quiz (template) 🗒
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| title | string | NOT NULL | |
| user_id | integer | NOT NULL | FK |
| quiz_directory_id| integer | NOT NULL | FK |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |

### SQLAlchemy Associations
- a `Quiz` belongs to `user_id `  
- a `Quiz` belongs to `quiz_directory_id`


## Quiz_Card
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| user_id | integer | NOT NULL | FK |
| quiz_id| integer | NOT NULL | FK |
| card_number| integer| NOT NULL | |
| question | string | NOT NULL| |
| is_multiple_choice_optional | boolean | NOT NULL| |
| is_frq_optional | boolean | NOT NULL| |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |
- a `Quiz_Card` belongs to `user_id `  
- a `Quiz_Card` belongs to `quiz_id`  

## Quiz_Card_Multiple_Choice
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| choice | string | NOT NULL | |
| is_correct_choice| boolean | NOT NULL | |
| quiz_card_id | integer | NOT NULL | FK |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |

### SQLAlchemy Associations
- a `Quiz_Card_Multiple_Choice` belongs to a `quiz_card_id `. 



## Quiz_Card_Active_Recall
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| answer | string | NOT NULL | |
| correct_answer| string | NOT NULL | |
| quiz_card_id | integer | NOT NULL | FK |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |

### SQLAlchemy Associations
- a `Quiz_Card_Multiple_Choice` belongs to a `quiz_card_id `. 

## User_Answer
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| user_id | integer | NOT NULL | FK |
| quiz_card_id | integer | NOT NULL | FK |
| user_active_answer | integer| NULL | |
| user_mc_answer | integer| NULL | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |
- a `User_Answer` belongs to `user_id `  
- a `User_Answer` belongs to `quiz_card_id` 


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


