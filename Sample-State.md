```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Guest",
        email: "guest@email.com"
      },
      2: {
        id: 2,
        username: "Jonathan",
        email: "jrl@email.com:"
      },
      3: {
        id: 3,
        username: "koolKid16",
        email: "kooKid@email.com"
      }
    },
    videos: {
      11: {
        id: 11,
        title: "Avengers",
        videoURL: "avengers-clip.com",
        length (in minutes): 10,       
        category: superheroes, mission-possible,
        overview: "An awesome movie where a team of superheroes save the day!",
        thumbnailURL: "images/avengers-pic",
        previewURL: "preview-avengers-clip.com"
      },
      11: {
        id: 12,
        title: "Schindler's List",
        videoURL: "schindler-vid.com",
        length (in minutes): 25,       
        category: history, mission-possible,
        overview: "The true story of a businessman in Kraków during the Holocaust era.",
        thumbnailPic: "images/schindlers-list-pic",
        previewURL: "schindler-clip.com"
      },
      25: {
        id: 25,
        title: "Emperor's New Groove",
        videoURL: "throw-back-movie.com",
        length (in minutes): 130,
        category: laughs, throw-back,
        overview: "A selfish emperor gets turned into a llama and makes some friends",
        thumbnailPic: "images/llama-pic",
        previewURL: "groove-clip.com"
      }
    },
    my_list: {
      10: {
        profileId: 1,
        videoId: 25,
      },
      11: {
        profileId: 2,
        videoId: 11,
      },
      12: {
        profileId: 1,
        videoId: 11,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 25 }
}
```