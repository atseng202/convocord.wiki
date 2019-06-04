```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "gage",
        email: "test@gmail.com",
        friendIds: []
      },
      2: {
        id: 2,
        username: "mod2",
        email: "test2@gmail.com",
        friendIds: [4]
      },
      3: {
        id: 3,
        username: "mod3",
        email: "test3@gmail.com",
        friendIds: []
      },
      4: {
        id: 4,
        username: "mod4",
        email: "test4@gmail.com"
      },
      5: {
        id: 5,
        username: "random",
        email: "test5@gmail.com"
      }
    },
    correspondentUsers: {
      4: {
        id: 4,
        username: "mod4",
        email: "test4@gmail.com"
      }
    },
    privateservers: {
      1: {
        id: 1,
        member_one_id: 2,
        member_two_id: 4,
        messageIds: [5,6],
        active: true 
      }
    },
    servers: {
      1: {
        id: 1, 
        moderator_id: 2,
        name: "NBA Discussion",
        memberIds: [1,2,3],
        categoryIds: [1,2]
      },
      2: {
        id: 2,
        moderator_id: 3,
        name: "Fantasy Basketball Strats",
        memberIds: [3,4,5],
        categoryIds: [3,4]			
      }
    },
    categories: {
      1: {
        id: 1, 
        server_id: 1,
        name: "Chats",
        channelIds: [1,2]
      },
      2: {
        id: 2,
        server_id: 1,
        name: "Teams",
        channelIds: [3]
      },
      3: {
        id: 3,
        server_id: 2,
        name: "General Section",
        channelIds: [4]
      },
      4: {
        id: 4,
        server_id: 2,
        name: "Drafting Section"
        channelIds: []
      }
    },
    channels: {
      1: {
        id: 1,
        category_id: 1,
        name: "general",
        messageIds: [1]
      },
      2: {
        id: 2,
        category_id: 1,
        name: "nba playoffs",
        messageIds: [2,3,4]
      },
      3: {
        id: 3,
        category_id: 2,
        name: "Toronto Raptors",
        messageIds: []
      },
      4: {
        id: 4,
        category_id: 3,
        name: "random channel",
        messageIds: []
      }
    },
    messages: {
      1: {
        id: 1,
        content: "Hello all",
        messageable_id: 1,
        messageable_type: "Channel",
        author_id: 1
      },
      2: {
        id: 2,
        content: "Best team to challenge Warriors?",
        messageable_id: 2,
        messageable_type: "Channel",
        author_id: 2
      },
      3: {
        id: 3,
        content: "Kawhi seems like the best option",
        messageable_id: 2,
        messageable_type: "Channel",
        author_id: 1
      },
      4: {
        id: 4,
        content: "Eh. Warriors are unstoppable",
        messageable_id: 2,
        messageable_type: "Channel",
        author_id: 3
      },
      5: {
        id: 5,
        content: "Direct message test by Mod 2",
        messageable_id: 3,
        messageable_type: "Privateserver",
        author_id: 2
      },
      6: {
        id: 6,
        content: "Response to DM by Mod 4",
        messageable_id: 3,
        messageable_type: "Privateserver",
        author_id: 4
      }
    }
  },
  ui: {
    loading: false 
  },
  errors: {
    session: ["Incorrect username/password inputted"]
  },
  session: { userId: 2 }
}
```