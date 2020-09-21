```
{
  entities: {
    tracks: {
      1: {
        id: 1,
        Title: "FOOLS",
        artistId: 32,
        awsUrl: "http://exampleurl.aws.com/1",
        genreId: 3,
        likerCount: 25,
      },
      2: {
        id: 2,
        body: "My My My!",
        artistId: 32,
        awsUrl: "http://exampleurl.aws.com/2",
        genreId: 3,
        likerCount: 5909,
      },
      3: {
        id: 3,
        body: "Distance",
        artistId: 11,
        awsUrl: "http://exampleurl.aws.com/3",
        genreId: 4,
        likerCount: 234,
      },
      4: {
        id: 4,
        body: "Georgia",
        artistId: 11,
        awsUrl: "http://exampleurl.aws.com/4",
        genreId: 4,
        likerCount: 645,
      },
      5: {
        id: 5,
        body: "DDU-DU DDU-DU",
        artistId: 100,
        awsUrl: "http://exampleurl.aws.com/5",
        genreId: 1,
        likerCount: 100354,
       }
     },
    users: {
      11: {
        id: 11,
        username: "Emily_King",
        email: "emmaking@outlook.com"
        uploadedTrackIds: [3, 4],
        imgUrl: "https://media.npr.org/assets/img/2019/01/22/emily-king_sq-4bb5e219bedf5097c23e473b352c279a3ca18ec8.jpg",
        likedTrackIds: [1, 5],    
        likedPlaylistIds: [220],
        playlistIds: [],
        followersIds: [32],
        artistsFollowingIds: [100],
        commentsIds: [2, 109, 330],
      },
      32: {
        id: 32,
        username: "Troye_Sivan",
        email: "tsivan2000@hotmail.com",
        description: "I'm from the UK",
        uploadedTrackIds: [1, 2],
        imgUrl: "https://upload.wikimedia.org/wikipedia/en/1/1e/Troye_Sivan_-_Bloom_%28Official_Album_Cover%29.png",
        likedTrackIds: [3, 4, 5],   
        likedPlaylistIds: [220],
        playlistIds: [1],    
        followersIds: [56, 98, 101],
        artistsFollowingIds: [14, 17, 100],
        commentsIds: [1, 3],
      },
      100: {
        id: 100,
        username: "BLACKPINK",
        email: "blackpinkofficial@blackpink.com",
        description: "",
        uploadedTrackIds: [5],
        imgUrl: "https://static.billboard.com/files/media/j29szj-Blackpink-3hnx-bb05-jz8w-2019-feat-billboard-rtbgstj-nxsh3zz-1548-1024x677.jpg?1"
        likedTrackIds: [2], 
        likedPlaylistIds: [],
        playlistIds: [220, 889, 431],
        followersIds: [11, 32, 45, 52, 77, 239],
        artistsFollowingIds: [],
        commentsIds: [],
      }
    }, 
    genres: {
      1: {
        id: 1,
        genre: K-pop,
      },
      3: {
        id: 3,
        genre: Pop,
      },
      4: {
        id: 4,
        genre: Soul,
      } 
    },
    comments: {
      1: {
        id: 1,
        body: "I love kpop!",
        trackId: 5,
        userId: 32,
        parentCommentId: [],
        replyIds: [],
        likerIds: [100],
      },
      2: {
         id: 2,
         body: "The lyrics on this song are amazing <3",
         trackId: 1,
         userId: 11,
         parentCommentId: [],
         replyIds: [3],
         likerIds: [],
      },
      3: {
         id: 3,
         body: "Thank you!",
         trackId: 1,
         userId: 32,
         parentCommentId: [2],
         replyIds: [],
         likerIds: [11],
      }
    },
    follows: {
      1: {
         id: 1,
         followerId: 11,
         artistId: 100,
      },
      2: {
         id: 2,
         followerId: 239,
         artistId: 100,
      },
      3: {
         id: 3,
         followerId: 98,
         artistId: 32,
      } 
    },
    likes: {
      1: {
         id: 1,
         likerId: 11,
         likableId: 5,
         likableType: "track",
      },
      3: {
         id: 3,
         likerId: 11,
         likableId: 3,
         likableType: "comment",
      },
      10: {
         id: 10,
         likerId: 100,
         likableId: 60,
         likableType: "playlist",
      } 
   },
   playlists: {
      45: {
        id: 45,
        title: "Top 40 Hits"
        genreId: 3,
        description: "",
        userId: 1,
        trackIds: [712, 918, 943],
        likerCount: 1003546541,
      },
      60: {
        id: 60,
        title: "K-Pop Dance Party!"
        genreId: 1,
        description: "All of the essential K-pop dance songs!",
        userId: 88,
        trackIds: [5, 7, 64, 240, 1002],
        likerCount: 546872,
      }
    }
  },
  ui: {
    loading: true/false,
    streaming/aws: continuous music player,
    modal: upload track, create playlist,
  },
  errors: {
    login: ["Incorrect username/password combination"],
    trackForm: ["Track title cannot be blank"],
    commentForm: ["Comment body cannot be blank"],
    playlistForm: ["Playlist must have genre"],
  },
  session: { currentUserId: 100 }
}