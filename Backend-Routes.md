# Backend API Routes
### Users
* GET /api/users/:userId
    - Gets users info and workouts to load dashboard
* POST /api/users
    - Sign up new user

### Session
* POST /api/session
    - log in a user
* DELETE /api/session
    - log out a user

### Routes
* GET /api/routes
    - Retrieve all the routes
* GET /api/routes/:routeId
    - Retrieve data for a single route
* POST /api/routes
    - Create a new route

### Workouts
* GET /api/workouts
    - Retrieve all workouts
* POST /api/workouts/:workoutId
    - Create a new workout
* GET /api/workouts/:workoutId
    - Retrieve a single workout
