
```js

{
    entities: {
        users: {
            1: {
                id: 1,
                name: "bubble sort",
                email: "bubble@gmail.com",
                birthday: 01/01/2020, // will this work??
                city: "nyc",
                work: "google",
            },
        },

        posts: {
            1: {
                id: 1,
                user_id: 1,
                post_id: 1,
                body: "hello, I am slow :("
            },
        },

        comments: {
            1: {
                id: 1,
                user_id: 1,
                post_id: 2,
                body: "comment on own post"
            },
        },

        likes: {
            1: {
                id: 1,
                post_id: 1,
                user_id: 1
            },
        },

        friends: {
            1: {
                id: 1,
                user_id: 1,
                friend_id: 2,
            },   
        },

        friend_requests: {
            1: {
                id: 1,
                user_id: 1,
                friend_id: 3,
            },   
        }

    },

    ui: {
        modal: (boolean),
        loading: (boolean)
    },

    session: {
        currentUserId: 1
    },

    errors: {
        login: ["username not found"],
    }

}
```