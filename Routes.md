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


# Backend Routes
### Users
* GET /api/users
    - Gets users / public workouts
* POST /api/users
    - Sign up new user
