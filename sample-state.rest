Artists: username, email, password digest, session token, band, bio
Albums: Artist_id, title, year, genre, image_url
Tracks: Album_id, User_id, title, 




{
  entities: {
    tracks: {
      1: {
        id: 1,
        title: "bluebirds like blueberries",
        artist_id: 11
        // current_user_likes allows us to know whether to post or delete a user's like!
        description: "the sound of blue"
      },
      2: {
        id: 2,
        title: "bluebirds also like blue potatoes",
        artist_id: 25,
        description: "the sound of blue"
      },
      3: {
        id: 3,
        title: "mayhaps I will sleep for the winter",
        artist_id: 25,
        description: "the sound of blue"
      }
    },
    albums: {
      1: {
        id: 1,
        title: "bluebirds like blueberries",
        artist_id: 11
        // current_user_likes allows us to know whether to post or delete a user's like!
        description: "the sound of blue"
      },
      2: {
        id: 2,
        title: "bluebirds also like blue potatoes",
        artist_id: 25,
        description: "the sound of blue"
      },
      3: {
        id: 3,
        title: "mayhaps I will sleep for the winter",
        artist_id: 25,
        description: "the sound of blue"
      }
    },
    artists: {
      11: {
        id: 11,
        username: "blue_macaw"
      }
      23: {
        id: 23,
        username: "blue_parakeet"
      },
      25: {
        id: 25,
        username: "blue_toucan" 
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: {
    id: 57,
    username: "blue_hawk"
  }
}