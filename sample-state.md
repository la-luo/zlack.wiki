# Sample State

    {
      entities: {
        messages: {
          1: {
            id: 1,
            content: "la's first message",
            authorId: 11,
            chatRoomId: 4,
            chatRoomType: "channel
          },
          2: {
            id: 2,
            content: "ray's first response",
            authorId: 25,
            chatRoomId: 4,
            chatRoomType: "channel
          }
        users: {
          11: {
            id: 11,
            username: "laluo2018",
            email: "rola.uiuc@gmail.com",
            likedChirpIds: [1],
            imgUrl: "img/la.png",
            subscribedChannels: [4],
            subscribedConversations: [1,2,17]
          },
          25: {
            id: 25,
            username: "ray1818",
            email: "ray1818@gmail.com",
            imgUrl: "img/ray.png",
            subscribedChannels: [3],
            subscribedConversations: [17]
          }
        }
        workspace: {
          1: {
             id: 1,
             name: "traveling",
             imgUrl: "img/travel.png",
             channelIds: [1,4]
           },
        }
        channels: {
           1: {
              id: 1,
              name: "general",
              workspaceId: 1,
              purpose: "For workspace-wide communication and announcements. All members are in this channel.",
              public: true,
              subscriberIds: [11,25]
           },
           4: {
              id: 4,
              name: "Thanksgiving trip",
              workspaceId: 1,
              purpose: "For workspace-wide communication and announcements. All members are in this channel.",
              public: true,
              subscriberIds: [11,25]
           }
        }
        conversations: {
           1: {
              id: 1,
              name: "slackbot",
              workspaceId: 1,
              subscriberIds: [11]
           },
           2: {
              id: 2,
              name: "laluo2018",
              workspaceId: 1,
              subscriberIds: [11]
           },
           3: {
              id: 3,
              name: "laluo2018, ray1818",
              workspaceId: 1,
              subscriberIds: [11,25]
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
 