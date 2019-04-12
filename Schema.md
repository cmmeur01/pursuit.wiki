# Pursuit App Schema

## Users Table
| column name  | data type  | details  |
|---|---|---|
| id  | int  | not null, primary key  |
| username  | string  | not null, unique, indexed  |
| password_digest  | string  | not null  |
| session_token  | string  | not null, unique, indexed |
| timestamps  | datetime  | not null  |



## Routes Table
| column name  | data type  | details  |
|---|---|---|
| id  | int  | not null, primary key  |
| user_id  | int  | not null, foreign key, indexed  |
| title  | string  | not null  |
| description  | text  |   |
| start_pos  | string  | not null  |
| end_pos  | string  | not null  |
| route  | string  | not null  |
| distance  | float  | not null  |
| elevation  | float  | not null  |
| timestamps  | datetime  | not null  |


# Workouts Table
id:
user_id:
route_id:
title:
description:
sport:
duration:
date: