```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "bobswraith@hotmail.com",
        accountIds: [11, 13],
      },
      2: {
        id: 2,
        body: "kurl0xic@aol.com",
        accountIds: [2]
      },
      3: {
        id: 3,
        email: "hellorolo@ymail.com",
        accountIds: [4, 15]
      }
    },
    profiles: {
      11: {
        id: 11,
        name: "dad",
        userId: 1,   
        myListVideoIds: [10, 21], 
        recommendedGenreIds: [22, 30],  
        image_url: "assest/images/default_1.png" 
      },
      13: {
        id: 13,
        username: "bob",
        userId: 1, 
        MyListVideoIds: [10],
        recommendedGenreIds: [22, 8],  
        image_url: "assest/images/default_2.png" 
      }
      2: {
        id: 2,
        username: "jason",
        userId: 2, 
        myListVideoIds: [10, 20],
        recommendedGenreIds: [23],  
        image_url: "assest/images/default_4.png" 
      }
      4: {
        id: 4,
        username: "Son",
        userId: 3, 
        myListVideoIds: [],
        recommendedGenreIds: [22, 30, 8, 13],
        image_url: "https://imgur.com/gallery/0OQpwYk"
      }
      15: {
        id: 4,
        username: "roomates",
        userId: 3, 
        myListVideoIds: [20, 21],
        recommendedGenreIds: [21, 30, 22], 
        image_url: "assest/images/default_3.png" 
      },
    },
    videos: {
      10: {
        id: 10,
        video_url: "https://Zimeo.com/14409336",
        trailer_id: 11,
        type: "movie",
        last_timestamp: "02:10:23",
        director: "Nelicia Low',
        description: "We all do terrible things when we think that no one is watching. When her distant husband cannot give her the love she desires, the lonely and insecure Hui will do anything to feel loved. Caught in an unusual love triangle with her autistic brother, Hui has found a constant source of comfort."
        year: 2016,
        averageRating: 5.0,
        genreIds: [30, 11, 23],

      },
      11: {
        id: 11,
        video_url: "https://vimeo.com/150537147",
        trailer_id: null,
        type: "movie",
        last_timestamp: "00:00:00",
        title: "freeze_trailer",
        director: null,
        description: null,
        year: null,
        averageRating: null,
        genreIds: [],

      },
      20: {
        id: 20
        video_url: "https://www.youtube.com/watch?v=pPkfq-Sasps&list=PLmOG9H4UaJmuRRp2AAYwOQ7fOkkYwU_G-&index=1",
        trailer_id: "https://www.youtube.com/watch?v=hkxdJdpgcaI",
        type: "show",
        last_timestamp: "08:32:05",
        title: "Sun and the Art of Dating episode 1",
        director: "Mochi Productions',
        description: "Sun does his homework. "
        year: 2012,
        averageRating: 3.0
        nextShowId: 21,
        genreIds: [13, 8, 23],

      },
      21: {
        id: 21,
        video_url: "https://www.youtube.com/watch?v=c9s4Bv25cww&list=PLmOG9H4UaJmuRRp2AAYwOQ7fOkkYwU_G-&index=2",
        trailer_id: "https://www.youtube.com/watch?v=hkxdJdpgcaI",
        type: "show",
        last_timestamp: "00:00:00",
        title: "Sun and the Art of Dating episode 2",
        director: "Mochi Productions',
        description: "Sun goes home."
        year: 2012,
        averageRating: 4.5
        nextShowId: null,
        genreIds: [13, 8, 22],
      },
    },
    genres: {
      8: {
        id: 8,
        name: "humor",
      }
      13: {
        id: 13,
        name: "web-series",
      }
      22: {
        id: 22,
        name: "romance",
      }
      23: {
        id: 23,
        name: "suspense",
      }
      30: {
        id: 30,
        name: "drama",
      }
      21: {
        id: 21,
        name: "chinese-language-film",
      }
    },
  },
  ui: {
    to_be: "continued",
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 3 }
}
```