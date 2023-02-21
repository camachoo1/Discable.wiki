```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "JasonCitron",
        email: "jasoncitron@gmail.com",
        status: "online",
      },

      2: {
        id: 2,
        username: "StanVishnevskiy",
        email: "stanvishnevskiy@gmail.com",
        status: "do not disturb",
      },

    servers: {
      11: {
        id: 11,
        name: "Jason's Server",
        owner_id: 1,      
      },

      25: {
        id: 25,
        name: "Stan's Better Server",
        owner_id: 2,
      }
    },

    channels: {
        1: {
           id: 1, 
           name: "general",
           serverId: 11,
        },

        2: {
           id: 2,
           name: "november-cohort"
           serverId: 11,
        },

        5: {
           id: 5,
           name: "general"
           serverId: 25,
        },

        7: {
           id: 7,
           name: "random"
           serverId: 25,
        }
    },

    friends: {
       1: {
          id: 1,
          user1_id: 1,
          user2_id: 2,
          status: "friends"
       }
    },

    messages: {
      1: {
          id: 1,
          author_id: 1,
          channel_id: 2,
          body: "best cohort"
          parent_id: null
      },

      2: {
          id: 2,
          author_id: 2,
          channel_id: 2,
          body: "definitely agree",
          parent_id: 1
      },
    }
  },

  ui: {
    loading: false,
  },

  errors: {
    login: ["Incorrect username/password combination"],
  },

  session: { currentUserId: 25 }
}
```