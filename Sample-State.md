# Pursuit Sample State

    {
      entities: {
        users: {
          1: {
            id: 1,
            username: "super_cyclist",
            routes: [1, 3],
            workouts: [1, 2, 5]
          },
          2: {
            id: 2,
            username: "ron_runner",
            routes: [2],
            workouts: [3, 4],
            avatar: "https://www.cutedogs.com/1.jpg"
          }
        },
        chirps: {
          1: {
            id: 1,
            body: "bluebirds like blueberries",
            authorId: 11,
            likerIds: [11, 25]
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