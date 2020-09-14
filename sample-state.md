### WIP

```{
  entities: {
    tracks: {
      1: {
        id: 1,
        Title: "FOOLS",
        artistId: 32,
        genreId: 3,
        likerIds: [11],
      },
      2: {
        id: 2,
        body: "My My My!",
        artistId: 32,
        genreId: 3,
        likerIds: [100],
      },
     3: {
        id: 3,
        body: "Distance",
        artistId: 11,
        genreId: 4,
        likerIds: [32],
      },
     4: {
        id: 4,
        body: "Georgia",
        artistId: 11,
        genreId: 4,
        likerIds: [32],
      },
     5: {
        id: 5,
        body: "DDU-DU DDU-DU",
        artistId: 100,
        genreId: 1,
        likerIds: [11, 32],
      }
    },
    users: {
       11: {
        id: 11,
        username: "Emily_King",
        tracks: [3, 4],
        genreId: 4,
        likedTrackIds: [1, 5],       
      },
      32: {
        id: 32,
        username: "Troye_Sivan",
        tracks: [1, 2],
        genreId: 3,
        likedTrackIds: [3, 4, 5],       
      },
      100: {
        id: 100,
        username: "BLACKPINK",
        tracks: [5],
        genreId: 1,
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
        likedTrackIds: [2], 
      }
    },
    genres: {
       1: {
         id: 1,
         genre: pop,
       },
       3: {
         id: 2,
         genre: TBD,
       },
       4: {
         id: 4,
         genre: TBD,
       } 
    },
    comments: {
       1: {
         id: 1,
         genre: pop,
       },
       3: {
         id: 2,
         genre: TBD,
       },
       4: {
         id: 4,
         genre: TBD,
       } 
     },
     follows: {
       1: {
         id: 1,
         genre: pop,
       },
       3: {
         id: 2,
         genre: TBD,
       },
       4: {
         id: 4,
         genre: TBD,
       } 
     },
     likes: {
       1: {
         id: 1,
         genre: pop,
       },
       3: {
         id: 2,
         genre: TBD,
       },
       4: {
         id: 4,
         genre: TBD,
       } 
     },
     playlists: {
       1: {
         id: 1,
         genre: pop,
       },
       3: {
         id: 2,
         genre: TBD,
       },
       4: {
         id: 4,
         genre: TBD,
       } 
     },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 100 }
}```