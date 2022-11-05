

> cse-media@1.0.0 test /root/project/server
> mocha --exit

Server listening on port 8081

  ✔ Should create a new user.
  ✔ Should create a new user.
  ✔ Should create a new user.
  Login (API)
    ✔ Should login.
    ✔ Should logout.

  Search for Users
    ✔ Should return a list of users.

  Make Friends
    ✔ Should create a friend request
{ request_id: 1, decision: true }
    ✔ Should accept a friend request
    ✔ Should create a friend request
{ request_id: 2, decision: true }
    ✔ Should accept a friend request

  Make Post & Comment
    ✔ Should create a post
    ✔ Should comment on the post
    ✔ Should like the post
    ✔ Should share a post

  View Posts
[
  {
    id: 2,
    date_created: '2022-11-05T02:51:39.331Z',
    user_id: 3,
    content: 'See how the mortals introduce themselves? So formal.',
    likes_count: 0,
    first_name: 'Thor',
    last_name: 'Odinson',
    liked: false,
    shared_post_id: 1,
    date_modified: null,
    shared_post: {
      id: 1,
      date_created: '2022-11-05T02:51:39.321Z',
      user_id: 2,
      content: 'I am Steve Rogers.',
      likes_count: 1,
      first_name: 'Steve',
      last_name: 'Rogers'
    }
  },
  {
    id: 1,
    date_created: '2022-11-05T02:51:39.321Z',
    user_id: 2,
    content: 'I am Steve Rogers.',
    likes_count: 1,
    first_name: 'Steve',
    last_name: 'Rogers',
    liked: false,
    shared_post_id: null,
    date_modified: '2022-11-05T02:51:39.329Z'
  }
]
    ✔ View posts
[
  {
    post_id: 1,
    user_id: 1,
    date_created: '2022-11-05T02:51:39.325Z',
    content: 'Can you believe this guy?',
    first_name: 'Tony',
    last_name: 'Stark'
  }
]
    ✔ View post comments


  16 passing (1s)