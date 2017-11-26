        {
          entities: {
            photos: {
              1: {
                id: 1, 
                author_id: 14,
                description: 'photo description',
                image_url: "/assets/cool_photo/arizona.jpg",
              },
              2: {
                id: 2, 
                author_id: 37,
                description: 'photo description',
                image_url: "/assets/cool_photo1/sf.jpg",
              }
            },
            users: {
              72: {
                id: 72, 
                username: 'seventyseven',
                image_url: "/assets/profilePhoto/me.jpg"
                photos: [array of photo ids],
                followers: [array of follower ids],
                following: [array of following ids]
              }, 
              34: {
                id: 34, 
                username: 'hahahi', 
                image_url: "https://imgur.com/83Jdlajs.png"
                photos: [array of photo ids],
                followers: [array of follower ids],
                following: [array of following ids]
              }
            }
          }, 
          session: {
            currentUser: {
              id: 13
            }
          }
          ui: {
            loading: true/false
          }
          errors: {
            sessionErrors: [],
            photoErrors: []
          }
        }