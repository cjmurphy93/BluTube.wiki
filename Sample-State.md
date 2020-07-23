```javascript
{
    entities: {
      videos: {
        1: {
          id: 1,
          title: "Charlie Bit Me",
          description: "That really hurt!",
          creatorId: 24,
          likerIds: [12],
          dislikerIds: [24],
          commentIds: [5, 6]
        },
        2: {
          id: 2,
          title: "Never Gonna Give You Up",
          description: "Never Gonna Let You Down",
          creatorId: 12,
          likerIds: [12, 24],
          dislikerIds: [],
          commentIds: [7]
        }
      },
      users: {
        12: {
          id: 12,
          username: "RickRolled",
          createdVideos: [2],
          likedVideos: [1, 2],
          dislikedVideos: [],
          commentsLeft: [5, 7]   
        },
        24: {
          id: 24,
          username: "charlie_bro",
          createdVideos: [1],
          likedVideos: [2],
          dislikedVideos: [1],
          commentsLeft: [6]   
        }
    },
    comments: {
      5: {
        id: 5,
        videoId: 1,
        body: "Never Gonna Make You Cry",
        commenterId: 12
      },
      6: {
        id: 6,
        videoId: 1,
        body: "CHARLIE!",
        commenterId: 24
      },
      7: {
        id: 7,
        videoId: 2,
        body: "Never Gonna Run Around and Desert You",
        commenterId: 12
      }
    }
   },
   ui: {
     loading: true/false
   },
   errors: {
     login: ["Incorrect username/password combination"],
     videoUploadForm: ["Video title cannot be blank"]
   },
   session: {currentUserId: 24 }
}
```