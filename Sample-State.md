```
{
   entities: {
     users: {
       1: {
         id: 1,
         name: Jon Snow,
         username: jon123,
         email: jon123@thrones.com,
         friends: [],
         posts: []
       },
       2: {
         id: 2,
         name: Robb Stark, 
         username: robb123,
         email: robb123@thrones.com,
         friends: [],
         posts: []
       },
       3: {
         id: 3,
         name: Tyrion Lannister, 
         username: tyrion123,
         email: tyrion123@thrones.com,
         friends: [],
         posts: []
       }
     },
     posts: {
       1: {
         id: 1,
         wall_id: 3,
         author_id: 3, 
         comment_ids: [],
         body: "A Lannister always pays his debts"
       },
       2: {
         id: 2,
         wall_id: 2,
         author_id: 2,
         comment_id: [],
         body: "I am King of the North!"
       }
     },
     comments: {
       1: {
         id: 1, 
         author_id: 2, 
         post_id: 1,
         body: "You must be very rich"
       },
       2: {
         id: 2,
         author_id: 3,
         post_id: 1,
         (Bonus)parent_comment_id: 1,
         body: "Yes indeed, I am"
       }
     }
   },
   ui: {
     modal: true/false
   },
   errors: {
     signUpForm: ["Password Must be a Minimum of 6 Characters"],
     legin: ["Incorrect Login/Password"],
     postForm: ["Post Body Cannot be Blank"],
     commentBody: ["Comment Body Cannot be Blank"]
   },

   session: {
     currentUserId: 3
   },
}
```



