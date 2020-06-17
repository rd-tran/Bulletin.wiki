```js
{
  entities: {
    users: {
      1: {
        id: 1,
        fname: 'Ryan',
        lname: 'Tran',
        username: 'ryan.tran',
        email: 'r_tran@gmail.com',
        birthday: 09/12/1994,
        gender: 'Male',
        friendRequestsSent: [4],
        fridnRequestsReceived: [3],
        friends: [2]
      },
      2: {
        id: 2,
        fname: 'Mochi',
        lname: 'Boy',
        username: 'mochi.boy',
        email: 'mochi@gmail.com',
        birthday: 7/14/2018,
        gender: 'Male',
        friendRequestsSent: [],
        fridnRequestsReceived: [],
        friends: [1]
      },
      3: {
        id: 3,
        fname: 'Mariya',
        lname: 'Takeuchi',
        username: 'mariya.takeuchi',
        email: 'm_takeuchi@gmail.com',
        birthday: 03/20/1955,
        gender: 'Female',
        friendRequestsSent: [1],
        fridnRequestsReceived: [],
        friends: []
      },
      4: {
        id: 4,
        fname: 'Mark',
        lname: 'Zuckerberg',
        username: 'mark.zuckerberg',
        email: 'm_zuckerberg@gmail.com',
        birthday: 05/14/1984,
        gender: 'Male',
        friendRequestsSent: [],
        fridnRequestsReceived: [1],
        friends: []
      }
    },
    posts: {
      1: {
        id: 1,
        authorId: 1,
        userId: 1,
        body: 'Testing testing. First attempt at making a Bulletin post!',
        createdAt: 'Wed Jun 27 2020 at 2:04 PM'
      },
      2: {
        id: 2,
        authorId: 4,
        userId: 1,
        body: 'The website is starting to come together, keep it up!',
        createdAt: 'Wed Jun 30 2020 at 9:57 PM'
      }
    },
    comments: {
      1: {
        id: 1,
        usserId: 1,
        postId: 1,
        body: 'Testing comments now!',
        parentId: undefined,
        createdAt: 'Wed Jun 27 2020 at 8:24 PM'
      }
    }
  },
  ui: {
    loading: inclusion: { in: [true, false] },
  },
  errors: {
    invalidEmail: [
      'The email or phone number you’ve entered doesn’t match any account.'
    ],
    invalidPass: ['The password you’ve entered is incorrect.']
  },
  session: {
    currentUserId: 18
  }
}
```