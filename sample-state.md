    {
      entities: {
        videos: {
          1: {
            id: 1,
            title: '...',
            description: '...',
            authorId: 1,
            url: '...',
            viewerIds:[1, 2],
            likeCounts: {
              likes: 1,
              dislikes: 1
            }
          },
          2: {
            id: 2,
            title: '...',
            description: '...',
            authorId: 2,
            url: '...',
            viewerIds:[1, 2],
            likeCounts: {
              likes: 1,
              dislikes: 1
            }
          }
        }，
        users: {
          1: {
            id: 1,
            username: '...',
            email: '...',
            authoredVideoIds: [1],
            subscribedChannelIds: [2]
          },
          2: {
            id: 2,
            username: '...',
            email: '...',
            authoredVideoIds: [2],
            subscribedChannelIds: [1]
          }
        },
        comments: {
          1: {
           id: 1,
           userId: 1,
           videoId: 2,
           body: '...',
           parentCommentId: null,
           likeCounts: {
             likes: 1,
             dislikes: 1,
           }
          },
          2: {
           id: 2,
           userId: 2,
           videoId: 1,
           body: '...',
           parentCommentId: null,
           likeCounts: {
             likes: 1,
             dislikes: 1,
           }
          }
        },
        videoLikes: {
          1: {
           likerId: 1,
           videoId: 2
          },
          2: {
           likerId: 2,
           videoId: 1
          }
        },
        commentLikes: {
          1: {
           likerId: 1,
           videoId: 2
          },
          2: {
           likerId: 2,
           videoId: 1
          }
        }
        subscribes: {
          1: {
           subscriberId: 1,
           channelId: 2
          },
          2: {
           subscriberId: 2,
           channelId: 1
          }
        }
      },
      ui: {
        loading: true/false
      },
      errors: {
        login: ["Incorrect username/password combination"],
        videoForm: ["Video title cannot be blank"],
        commentForm: ["Comment body cannot be blank"]
      },
      session: { currentUserId: 1}
    }