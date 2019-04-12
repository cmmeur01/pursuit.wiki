# Pursuit Sample State

    {
      entities: {
        users: {
          1: {
            id: 1,
            username: "super_cyclist",
            routeIds: [1, 3],
            workoutIds: [1, 2, 5]
          },
          2: {
            id: 2,
            username: "ron_runner",
            routeIds: [2],
            workoutIds: [3, 4],
            avatar: "https://www.cutedogs.com/1.jpg"
          }
        },
        routes: {
          1: {
            id: 1,
            userId: 1,
            title: "Mountain roads",
            description: "7,000ft of climbing",
            distance: 15000,
            elevation: 7000,
            start: "googlemaps polyline string",
            end: "googlemaps polyline string",
            route: "googlemaps polyline string"
          },
          2: {
            id: 2,
            userId: 2,
            title: "Flat roads",
            distance: 5000,
            elevation: 50,
            start: "googlemaps polyline string",
            end: "googlemaps polyline string",
            route: "googlemaps polyline string"
          }
        },
        workouts: {
          1: {
            id: 1,
            userId: 1,
            routeId: 1,
            title: "Fun Saturday!",
            description: "Had one flat tire during the ride",
            sport: "cycling",
            duration: 150,
            date: 4/12/2019,
            shared: true
          },
          3: {
            id: 3,
            userId: 2,
            routeId: 2,
            title: "Marathon practice",
            sport: "running",
            duration: 180,
            date: 4/08/2019,
            shared: true
          }
        }
      },
      ui: {
        loading: true/false
      },
      errors: {
        login: ["Incorrect username/password combination"],
        workoutForm: [],
        routeBuilder: ["Route must have an end point"]
      },
      session: { currentUserId: 2 }
    }