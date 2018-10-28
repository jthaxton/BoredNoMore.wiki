
```JS
{
  entites: {
      users: {
          1: {
              info: {
                  name: "Tester",
                  email: "testing@borednomore.com",
              },
              currentPreferences: {
                  zip: 94111,
                  cuisine: ["chinese", "italian", "bbq"],
                  genres: ["action", "fantasy", "comedy"],
                  eventType: ["active", "beautysvc", "food"],
                  streamingSubs: ["hulu", "netflix"]
              },
              pastChoices: {
                  restaurants: ["restaurant1", "restaurant2", "restaurant3"],
                  events: ["event1", "event2"],
                  movies: ["movie1", "movie2", "movie3", "movie4"],
                  streaming: {
                      netflix: ["netflix_id1", "netflix_id2", "netflix_id3"],
                      "hulu": ["hulu_id1"],
                      "amazon_prime": ["amazonPrime_id1", "amazonPrime_id2"],
                      "hbo": ["hbo_id1", "hbo_id2"]
                  }
              }
          }    
          
      }
  },
  api_results: {
    restaurants: [
      {rest1},
      {rest2},
      {rest3},
      {rest4}
    ]
  }
  ui: {
      modal: false
  },
  session: {
      errors: ["error1", "error2"],
      currentUserId: 1,
      form: {
        formStep: 1,
        name: "Me",
        email: "",
        password: "",
        location: "",
        genres: [],
        cuisines: [],
        eventTypes: [],
        subs: []
        },
  }
}
```