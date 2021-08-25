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


## Workspace 📁
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| user_id | integer | NOT NULL | FK |
| name | string | NOT NULL | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |
- a `Workspace` belongs to `Users `  


## Quiz_Directories 📁
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| user_id | integer | NOT NULL | FK |
| name | string | NULL | |
| workspace_id| integer | NOT NULL | FK |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | | 


## Quiz_Templates (template) 🗒
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| title | string | NOT NULL | |
| description| string | NOT NULL | |
| user_id | integer | NOT NULL | FK |
| quiz_directory_id| integer | NOT NULL | FK |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |


## Quiz_Cards
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| user_id | integer | NOT NULL | FK |
| quiz_id| integer | NOT NULL | FK |
| card_number| integer| NOT NULL | |
| question | string | NOT NULL| |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |


## Quiz_Card_Active_Recall_Utility
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| correct_answer| string | NOT NULL | |
| is_utility| boolean | NOT NULL | |
| quiz_card_id | integer | NOT NULL | FK |  unique |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |


## User_Active_Recall_Answer
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| user_id | integer | NOT NULL | FK |
| quiz_card_id | integer | NOT NULL | FK |
| quiz_active_recall_utility_id | integer | NOT NULL | FK |
| user_active_answer | integer| NULL | |
| user_previous_answer | integer| NULL | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |
- a `User_Answer` belongs to `user_id `  
- a `User_Answer` belongs to `quiz_card_id` 





***
## extra


## Quiz_Card_Multiple_Choice_Utility
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| choice | string | NOT NULL | |
| is_correct_choice| boolean | NOT NULL | |
| is_utility| boolean | NOT NULL | |
| quiz_card_id | integer | NOT NULL | FK |  unique |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |


## User_Multiple_Choice_Answer
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| user_id | integer | NOT NULL | FK |
| quiz_card_id | integer | NOT NULL | FK |
| quiz_active_recall_utility_id | integer | NOT NULL | FK |
| user_answer | integer| NULL | |
| user_previous_answer | integer| NULL | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |

| is_multiple_choice_optional | boolean | NOT NULL| |
| is_frq_optional | boolean | NOT NULL| |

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
