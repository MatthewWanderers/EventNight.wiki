## Sample State
```javascript
      {
        entities: {
          events: {
            1: {
              id: 1,
              desc: "come see this band live!",
              organizerId: 11,
              tickets available: 12,
              start time: April 1st, 10pm
              end time: April 2nd, 2am
              // currentUserRegistered allows us to know whether the current user is coming
              currentUserRegistered: false
            },
            2: {
              id: 2,
              desc: "attend this workshop to get good at programming",
              organizerId: 25,
              tickets available: 12,
              start time: April 1st, 10pm
              end time: April 2nd, 2am
              currentUserRegistered: true
            },
            3: {
              id: 3,
              desc: "drink tea and read books in my living room!",
              organizerId: 25,
              tickets available: 12,
              start time: April 1st, 10pm
              end time: April 2nd, 2am
              currentUserRegistered: true
            }
          },
          users: {
            11: {
              id: 11,
              username: "matthew",
              imgUrl: "assets.some_guy/whatever"
            }
            23: {
              id: 23,
              username: "andres",
              imgUrl: "I'll have to look up some good photos for my seeds"
            },
            25: {
              id: 25,
              username: "blue_toucan",
              imgUrl: "events will need imgUrls too, as well as location and category"
            }
          }
        },
        ui: {
          loading: true/false (not sure what this is refering to?)
        },
        errors: {
          login: ["Incorrect username/password combination"],
          chirpForm: ["Chirp body cannot be blank"],
        },
        session: {
          currentUser: {
            id: 57,
            username: "Secret_Identity",
            imgUrl: ''.
            location: "Oakland, CA"
          }
        }
      }
```