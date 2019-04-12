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
| id  | int  |   |
| user_id  | int  |   |
| title  | string  |   |
| description  | text  |   |
| start_pos  |   |   |
| end_pos  |   |   |
| route  |   |   |
| distance  | float  |   |
| elevation  | float  |   |
| timestamps  | datetime  |   |


# Workouts Table
id:
user_id:
route_id:
title:
description:
sport:
duration:
date: