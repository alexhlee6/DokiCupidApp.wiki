```javascript
{
  entities: {
    users: {
      11: {
        id: 11,
        username: "tomioka_giyuu",
        fname: "Giyuu",
        profile_id: 14,
        icon_url: "/photos/35",
        matched_user_ids: [25, 51, 89, 90, 102]
      },
      25: {
        id: 25,
        username: "sato_mafuyu",
        fname: "Mafuyu",
        profile_id: 29,
        icon_url: "/photos/51",
        matched_user_ids: [11, 33, 89, 93, 121]
      }
    },
    profiles: {
      14: {
        id: 14,
        fname: "Giyuu",
        user_id: 11,
        location: <some zipcode>,
        bio: "I'm only looking to make friends",
        looking_for: "Friends",
        compatibility_answers: "YNYYNNNYYN",
        image_urls: ["/photos/14", "/photos/54"]
      },
      29: {
        id: 29,
        fname: "Mafuyu",
        user_id: 25,
        location: <some zipcode>,
        bio: "I like to sing and listen to music",
        looking_for: "Relationship",
        compatibility_answers: "YNYYYNNYYY",
        image_urls: ["/photos/22", "/photos/76", "/photos/39"]
      }
    }
  },
  ui: {
    loading: true/false,
    notifications: 1
  },
  errors: {
    login: ["Incorrect username/password combination"],
    profile: ["Please fill out all of the required fields"]
  },
  session: {
    currentUserId: 25, 
    currentUserUsername: "sato_mafuyu",
    currentUserMatchedUserIds: [11, 33, 89, 93, 121],
    currentUserMessageIds: [18, 21, 23, 53, 74, 80],
    currentUserCompatibilityAnswers: "YNYYYNNYYY",
    currentUserLocation: <some zipcode>, 
    currentUserFName: "Mafuyu",
    currentUserMatchQueueIds: [24, 63, 31, 35, 56]
  }
}
```
