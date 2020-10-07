# **Postgres Database Schema**
## **`users`**
|       column name      	| data type 	| details               	|
|---------------------- 	|-----------	|-----------------------	|
| id                     	|  integer  	| not null, primary key 	|
| password_digest        	|   string  	|        not null       	|
| session_token          	|   string  	|        not null       	|
| email                  	|   string  	|        not null       	|
| reset_password_token   	|   string  	|                       	|
| reset_password_sent_at 	| datetime  	|                       	|
| username                  	| string    	| not null              	|
| image_url              	|           	|                       	|


* index on `session_token`

## **`Artist`**
| column name            	| data type 	| details               	|
|------------------------	|-----------	|-----------------------	|
| id                     	|  integer  	| not null, primary key 	|
| city_id                  	|  integer  	| not null, foreign key             	|
| hsbn_id                	|  integer  	| not null, foreign key 	|
| rname                  	|   string  	| not null              	|
| bname                  	|   string  	| not null              	|


## **`cities`**
| column name  	| data type 	| details               	|
|--------------	|:---------:	|-----------------------	|
| id           	|  integer  	| not null, primary key 	|
| city_name 	|   string  	| not null              	|
| coordinates 	|   integer  	| not null              	|


## **`hsbn`**
| column name          	| data type 	| details               	|
|----------------------	|:---------:	|-----------------------	|
| id                   	|  integer  	| not null, primary key 	|
| city_id            	|  integer  	| not null, foreign key         |
| coordinates 	        |   integer  	| not null              	|





* `city_id` references clients table
  * indexed
* `hsbn_id` references users table 
  * indexed
* `haircut_id` references haircuts tables
  * indexed
* index on `[client_id, haircut_id, barber_id]`, unique: true 