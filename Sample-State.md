```
{
   entities: {
       users: {
           1: {
            id: 1,
            username: 'Chris'
           },
           2: {
            id: 2,
            username: 'Winston'
           }
       },
       bills: {
           1: {
            id: 1,
            description: 'chipotle',
            settlement: false,
            amount_owed: 20,
            total_paid: 40,
            lender_id: 1,
            ower_id: 2,

           },
           2: {
            id: 2,
            description: 'Sky Diving',
            settlement: false,
            amount_owed: 50,
            total_paid: 100,
            lender_id: 2,
            ower_id: 1,
           }
       },
       friends: {
           1: {
            id: 1,
            sending_id: 1,
            receiving_id: 2,
            status: 'accepted'
           }
       },
       comments: {
           1: {
            id: 1,
            bill_id: 1,
            author_id: 2,
            body: "They could have put more sauce" 
           },
           2: {
            id: 2,
            bill_id: 2,
            author_id: 1,
            body: "Lets do that again"
           }
       }
   },
   session: { 
      currentUserId: 2
   }
   ui: {
   },
   errors: {  
    login: ["Invalid Username and Password"],   
   },
}
```