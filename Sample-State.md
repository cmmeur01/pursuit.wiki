# Pursuit Sample State

    {
      entities: {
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
          },
          3: {
            id: 3,
            body: "bluebirds are more like fruit",
            authorId: 11,
            likerIds: [25]
          }
        },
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
            imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
          }
        }
      },
      ui: {
        loading: true/false
      },
      errors: {
        login: ["Incorrect username/password combination"],
        chirpForm: ["Chirp body cannot be blank"],
      },
      session: { currentUserId: 25 }
    }