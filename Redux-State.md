# Example Redux State

```javascript
{
   users: {
      1: {
         id: 1,
         username: "Demo",
         email: "demo@aa.io"
      },
   },
   groups: {
      1: {
         id: 1,
         name: "LA Pizza Boys",
         description: "We discover new pizza places in the LA area",
         member_ids: [1, 2, 3, 4],
         owner_id: 1,
         event_ids: [1, 2, 4, 5, 6],
         location: LA, California,
         background_img: "image_url"
      },
      2: {
         id: 2,
         name: "Pho King",
         description: "A group for pho enthusiasts.",
         member_ids: [3, 5, 6],
         owner_id: 1,
         event_ids: [3],
         location: SF, California,
         background_img: "image_url"
      }
   },
   events: {
      1: {
         id: 1,
         title: "Pizza Party",
         description: "We're meeting at Joe's Pizza next thursday at 6:00 to try the place out.",
         location: "address_in_city",
         group_id: 1,
         owner_id: 2,
         date: "date_time",
         background_img: "image_url",
         attendee_list: [1, 2]
      },
      2: {
         id: 2,
         title: "Chinese Food Potluck",
         description: "lectus nulla at volutpat diam ut venenatis tellus in metus vulputate eu scelerisque felis",
         location: "address_in_city",
         group_id: 1,
         owner_id: 1,
         date: "date_time",
         background_img: "image_url",
         attendee_list: [1, 2]
      },
      3: {
         id: 3,
         title: "diam maecenas ultricies mi eget",
         description: "molestie at elementum eu facilisis sed odio morbi quis commodo",
         location: "address_in_city",
         group_id: 2,
         owner_id: 2,
         date: "date_time",
         background_img: "image_url",
         attendee_list: [1, 2]
      },
      4: {
         id: 4,
         title: "arcu risus quis varius quam",
         description: "donec enim diam vulputate ut pharetra sit amet aliquam id",
         location: "address_in_city",
         group_id: 1,
         owner_id: 2,
         date: "date_time",
         background_img: "image_url",
         attendee_list: [1, 2]
      }
   },
   session: {
      user: {
         id: 1,
         name: 'Demo'
      }
   },
   errors: [
         "Unauthorized",
         "Incorrect username/password combination",
         "Title cannot exceed 20 characters in length",
         "Group names must be at least 5 characters long.",
         "Event names must be at least 5 characters long.",
         "Location is required"
      ]
}
```