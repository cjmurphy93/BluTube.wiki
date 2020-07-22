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
          commenterIds: [12, 24]
        },
        2: {
          id: 2,
          title: "Never Gonna Give You Up",
          description: "Never Gonna Let You Down",
          creatorId: 12,
          likerIds: [12, 24],
          dislikerIds: [],
          commenterIds: [12]
        }
      },
      users: {
        12: {
          id: 12,
          username: "RickRolled",
          createdVideos: [2],
          likedVideos: [1, 2],
          dislikedVideos: [],
          commentedVideos: [1, 2]   
        },
        24: {
          id: 24,
          username: "charlie_bro",
          createdVideos: [1],
          likedVideos: [2],
          dislikedVideos: [1],
          commentedVideos: [1]   
        }
    },
   },
   ui: {
     loading: true/false
   },
   errors: {
     login: ["Incorrect username/password combination"],
     UploadVideoForm: ["Video title cannot be blank"]
   },
   session: {currentUserId: 24 }
}
```