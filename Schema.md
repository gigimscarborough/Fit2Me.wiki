Mongo DB Database Schema

|users   | data type  |  details |
|---|---|---|
|`id`  |objectid   |not null, primary key   |
|`email`   | string  |not null, unique, indexed  |
|`first_name` |string   |not null   |
|`last_name`   |string   |not null   |
|`has_location`   |boolean   |not null   |
|`can_travel`   |boolean   |not null   |


|trainers   | data type  |  details |
|---|---|---|
|`id`|objectid|not null, primary key   |
|`first_name` |string   |not null   |
|`last_name`   |string   |not null   |
|`has_location`   |boolean   |not null   |
|`can_travel`   |boolean   |not null   |
|`daily_availability`| string |not null|
|`experience-level`| string |not null|
|`specialities`| array |not null - minimum of 3|

|location   | data type  |  details |
|---|---|---|
|`id`|objectid|not null, primary key   |
|`owner_id(either user or trainer)` |objectid   |not null   |
|`address` |object   |not null   |
|`equipment` |array   |not null   |


|workouts  | data type  |  details |
|---|---|---|
|`id`|objectid|not null, primary key   |
|`trainer_id`|objectid|not null, indexed foreign key|
|`user_id`|objectid|not null, indexed, foreign key|
|`date`|string |not null|
|`time`|string |not null|
|`location`|string|not null|
|`workout_type`|string||


|reviews  | data type  |  details |
|---|---|---|
|`id`|objectid|not null, primary key|
|`trainer_id`|objectid|not null, indexed, foreign key|
|`user_id`|objectid|not null, indexed, foreign key|
|`body`|text|not null|
|`workout_date`|string|not null |
|`rating`|integer|not null|
|`created_at`|timestamp|not null|
|`updated_at`| timestamp|not null|





