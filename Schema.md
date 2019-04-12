# Pursuit App Schema

## Users Table
| column name  | data type  | details  |
|---|---|---|
| id  | int  | not null, primary key  |
| username  | string  | not null, unique, indexed  |
| password_digest  | string  | not null  |
| session_token  | string  | not null, unique, indexed |
| avatar  | string  |  |
| timestamps  | datetime  | not null  |

User has_many :routes, :workouts

## Routes Table
| column name  | data type  | details  |
|---|---|---|
| id  | int  | not null, primary key  |
| user_id  | int  | not null, foreign key, indexed  |
| title  | string  | not null, unique  |
| description  | text  |   |
| start  | string  | not null  |
| end  | string  | not null  |
| route  | string  | not null  |
| distance  | float  | not null  |
| elevation  | float  | not null  |
| timestamps  | datetime  | not null  |

Routes belong_to :user, has_many :workouts

## Workouts Table
| column name  | data type  | details  |
|---|---|---|
| id  | int  | not null, primary key  |
| user_id  | int  | not null, foreign key, indexed  |
| route_id  | int  | not null, foreign key, indexed  |
| title  | string  | not null, unique  |
| description  | text  |   |
| sport  | string  | not null , indexed |
| duration  | int  | not null  |
| date   | datetime  | not null  |
| shared   | boolean  | not null, indexed  |
| timestamps  | datetime  | not null  |

Workouts belong_to :user