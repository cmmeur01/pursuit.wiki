# Pursuit App Schema

## Users Table
| column name  | data type  | details  |
|---|---|---|
| id  | int  | not null, primary key  |
| username  | string  | not null, unique, indexed  |
| password_digest  | string  | not null  |
| session_token  | string  | not null, unique, indexed |
| timestamps  | datetime  | not null  |

# Routes Table
id:
user_id:
title:
description:
start:
end:
route between start and end
distance:
elevation:

# Workouts Table
id:
user_id:
route_id:
title:
description:
sport:
duration:
date: