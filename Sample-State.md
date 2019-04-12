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
            body: "bluebirds also like blue potatoes",
            authorId: 25,
            likerIds: []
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