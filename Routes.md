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
    * RouteBuilder (allows users to create / save new routes)
* /routes/routeId
    * RouteShow / LeaderBoard (displays route with fastest workouts for a selected sport)
* /workouts
    * UserWorkout (shows all of the users workouts)
* /workouts/workoutId
    * WorkoutShow (shows individual workout)
* /workouts/all
    * WorkoutIndex (shows all workouts)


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


