# Frontend Routes

* /
    * IndexDashboard / modal to sign up / log in (dashboard lists statistics for user, time, distance, elevation per sport)
* /signup
    * SessionForm
* /login
    * SessionForm
* /routes
    * RouteIndex (list of all routes)
* /routes/builder
    * RouteBuilder (allows users to create / save new routes, all are public)
* /routes/routeId
    * RouteShow / LeaderBoard (displays route with fastest workouts for a selected sport)
* /workouts
    * UserWorkout (shows all of the users workouts)
* /workouts/workoutId
    * WorkoutShow (shows individual workout if user is owner / it's public)
* /workouts/all
    * WorkoutIndex (shows all public workouts)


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
    - Retrieve all PUBLIC workouts
* GET /api/workouts/:userId
    - Retrieve all of a users workouts
* POST /api/workouts/:userId
    - Create a new workout for a user
* GET /api/user/:userId/workouts/:workoutId
    - Retrieve a single workout (must be the owner, unless public)


