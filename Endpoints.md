# Kunto Api Endpoints
### Create user
Link: /users/create/

Method: POST

JSON contains: username, first_name, last_name, password, days(initialize with "[]")

### Generate session token
Link: /api-token-auth/

Method: POST

JSON contains: username, password

### Refresh token(while it's still available)
Link: /api-token-refresh/

Method: POST

JSON contains: token

## Every upcoming endpoint needs in header the following:
> Authorization: JWT <your_token>

### Retrieve user details
Link: users/**id**

Method: GET

JSON contains: nothing

### Create day model
Link: day/create

Method: POST

JSON contains: coefficient, good_standing_time, bad_standing_time, total_time, done_training

### List all day models of current user
Link: day/create

Method: GET

JSON contains: nothing

### Retrieve specific day
Link: day/**id**

Method: GET

JSON contains: nothing

### Update day model

Link: day/**id**

Method: PATCH

JSON contains: coefficient, good_standing_time, bad_standing_time, total_time, done_training


### Update day model

Link: day/**id**

Method: PATCH

JSON contains: coefficient, good_standing_time, bad_standing_time, total_time, done_training

