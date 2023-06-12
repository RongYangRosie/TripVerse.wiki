API Reference
To test our backend API, please follow the link provided below. If the backend is running properly, you should see a Hello World! message.

    https://api.ourtripverse.com/

API Endpoints

    GET /: This endpoint returns a Hello World! message.

Auth Endpoints

    POST /api/auth/signup: Register a new user. It returns a User object.

    Request body:

    Required: {name: String, email: String, password: String}

    Optional: {description: String, firstName: String, lastName: String, phone: String, avatarUrl: String, backgroundUrl: String}

    POST /api/auth/signin: Login with email and password. It returns a User object and set an access_token cookie.

    Request body:

    Required: {email: String, password: String}

User Endpoints

    GET /api/user/:id: Get the user information whose ID is id. Login needed. It returns a User object.

    PUT /api/user/:id: Update the user information whose ID is id. Login needed. It returns the updated User object.

    Request body:

    Optional: {name: String, password: String, description: String, firstName: String, lastName: String, phone: String, avatarUrl: String, backgroundUrl: String}

    PUT /api/user/sub/:userId: Subscribe a user whose ID is userId. Login needed.

    PUT /api/user/unsub/:userId: Unsubscribe a user whose ID is userId. Login needed.

    PUT /api/user/rate/:userId: Rate a user whose ID is userId. Login needed. It returns the updated User object.

    Request body:

    Required: {rating: Number, comment: String}

    DELETE /api/user/:id: Delete the user whose ID is id. Login needed.

Group Endpoints

    POST /api/group/: Create a new group owned by the current login user. Login needed. It returns a Group object. For startDate and endDate, you should pass a date string to it, like "2023-01-01";

    Request body:

    Required: {name: String, origin: String, destination: String, startDate: Date, endDate: Date}

    Optional: {description: String, imgUrl: String}

    GET /api/group/search?name=${name}: Search for groups whose group name is name. name is a query parameter. It returns an array of matched Group objects with maximum number of 9.

    GET /api/group/random: Get random groups from database. It returns an array of 9 Group objects.

    GET /api/group/owned?targetId=${targetId}: Get all groups owned by the user whose ID is targetId. Login needed. It returns an array of Group objects.

    GET /api/group/joined?targetId=${targetId}: Get all groups that the user, whose ID is targetId, has joined including the owned groups. Login needed. It returns an array of Group objects.

    GET /api/group/:id: Get the group whose group ID is id. Login needed. It returns a Group object.

    PUT /api/group/join/:id: Join the group whose group ID is id. Login needed. It returns the updated Group object.

    PUT /api/group/quit/:id: Quit the group whose group ID is id. Login needed. It returns the updated Group object.

    PUT /api/group/transfer/:id?targetId=${userId}: Transfer the owner of the group whose group ID is id to the user whose ID is userId. targetId is a query parameter. Login needed. It returns the updated Group object.

    PUT /api/group/remove/:id?targetId=${userId}: Remove the member whose ID is userId from the group whose group ID is id. targetId is a query parameter. Login needed. It returns the updated Group object.

    PUT /api/group/like/:id: Like the group whose group ID is id. Login needed. It returns the updated Group object.

    PUT /api/group/dislike/:id: Cancel the like of the group whose group ID is id. Login needed. It returns the updated Group object.

    PUT /api/group/:id: Update the group whose group ID is id. Login needed. It returns the updated Group object.

    Request body:

    Optional: {name: String, description: String, origin: String, destination: String, startDate: Date, endDate: Date, imgUrl: String}

    DELETE /api/group/:id: Delete the group whose group ID is id. Login needed.

Channel Endpoints

    POST /api/channel/:groupId: Create a new channel in the group whose group ID is groupId. Login needed. It returns a Channel object.

    Request body:

    Required: {name: String}

    GET /api/channel/owned/:groupId: Get all owned channels in the group whose group ID is groupId. Login needed. It returns an array of Channel objects.

    GET /api/channel/joined/:groupId: Get all joined channels (including owned) in the group whose group ID is groupId. Login needed. It returns an array of Channel objects.

    GET /api/channel/:id: Get the channel whose channel ID is id. Login needed. It returns a Channel object.

    PUT /api/channel/join/:id: Join the channel whose channel ID is id. Login needed. It returns the updated Channel object.

    PUT /api/channel/quit/:id: Quit the channel whose channel ID is id. Login needed. It returns the updated Channel object.

    PUT /api/channel/transfer/:id?targetId=${userId}: Transfer the owner of the channel whose channel ID is id to the user whose ID is userId. targetId is a query parameter. Login needed. It returns the updated Channel object.

    PUT /api/channel/remove/:id?targetId=${userId}: Remove the member whose ID is userId from the channel whose channel ID is id. targetId is a query parameter. Login needed. It returns the updated Channel object.

    PUT /api/channel/:id: Update the channel whose channel ID is id. Login needed. It returns the updated Channel object.

    Request body:

    Optional: {name: String}

    DELETE /api/channel/:id: Delete the channel whose channel ID is id. Login needed.

DatePlan Endpoints

    POST /api/dateplan/:channelId: Create a new date plan in the channel whose channel ID is channelId. Login needed. It returns a DatePlan object. The form of date should be yyyy-mm-dd.

    Request body:

    Required: {date: String}

    GET /api/dateplan/all/:channelId: Get all date plans in the channel whose channel ID is channelId. Login needed. It returns an array of DatePlan objects.

    GET /api/dateplan/:id: Get the date plan whose date plan ID is id. Login needed. It returns a DatePlan object.

    PUT /api/dateplan/:id: Update the date plan whose date plan ID is id. Login needed. It returns the updated DatePlan object.

    Request body:

    Optional: {date: String}

    DELETE /api/dateplan/:id: Delete the date plan whose date plan ID is id. Login needed.

Place Endpoints

    POST /api/place/:datePlanId: Create a new place in the date plan whose date plan ID is datePlanId. Login needed. It returns a Place object. The form of startTime and endTime should be like hh:mmAM or hh:mmPM.

    Request body:

    Required: {name: String}

    Optional: {note: String, startTime: String, endTime: String}

    GET /api/place/all/:datePlanId: Get all places in the date plan whose date plan ID is datePlanId. Login needed. It returns an array of Place objects.

    GET /api/place/:id: Get the place whose place ID is id. Login needed. It returns a Place object.

    PUT /api/place/:id: Update the place whose place ID is id. Login needed. It returns the updated Place object. The form of startTime and endTime should be like 12:30PM, 1:02AM, etc.

    Request body:

    Optional: {name: String, note: String, startTime: String, endTime: String}

    DELETE /api/place/:id: Delete the place whose place ID is id. Login needed.

Bill Endpoints

    POST /api/bill/:datePlanId: Create a new bill in the date plan whose date plan ID is datePlanId. Login needed. It returns a Bill object. payer is the ObjectId referring to a User object. debt is an array of object {user: ObjectId, balance: Number} where user is the ObjectId referring to a User object and balance is a Number larger than 0.

    Request body:

    Required: {description: String, payer: ObjectId, debt: [{user: ObjectId, balance: Number}]}

    GET /api/bill/all?channelId=${channelId}: Get all bills in the channel whose channel ID is channelId. Login needed. It returns an array of Bill objects.

    GET /api/bill/all?datePlanId=${datePlanId}: Get all bills in the date plan whose date plan ID is datePlanId. Login needed. It returns an array of Bill objects.

    GET /api/bill/:id: Get the bill whose bill ID is id. Login needed. It returns a Bill object.

    PUT /api/bill/:id: Update the bill whose bill ID is id. Login needed. It returns the updated Bill object. payer is the ObjectId referring to a User object. debt is an array of object {user: ObjectId, balance: Number} where user is the ObjectId referring to a User object and balance is a Number larger than 0.

    Request body:

    Required: {description: String, payer: ObjectId, debt: [{user: ObjectId, balance: Number}]}

    DELETE /api/bill/:id: Delete the bill whose bill ID is id. Login needed.

Debt Endpoints

    PUT /api/debt/:id: Settle up a debt or not. Login needed. It returns the updated Debt object. settled could be true or false. If settled is true, it means this debt is settled up.

    Request body:

    Required: {settled: Boolean}

    GET /api/debt/user/:userId: Get all debts of the user whose user ID is userId across all channels. Login needed. It returns an array of Debt objects. In the Debt object, a positive balance means userId owes money to targetId. If it is negative, it means targetId owes money to userId.

    GET /api/debt/user/:userId?channelId=${channelId}: Get all debts of the user whose user ID is userId in the channel whose channel ID is channelId. Login needed. In the Debt object, a positive balance means userId owes money to targetId. If it is negative, it means targetId owes money to userId. This endpoint gets all debts only in the specified channel.

Post Endpoints

    POST /api/post: Create a new post. Login needed. It returns a Post object.

    Request body:

    Required: {title: String, content: String}

    Optional: {imgUrls: [String]}

    GET /api/post/search?title=${title}: Search for posts whose post title is title. title is a query parameter. It returns an array of matched Post objects with maximum number of 9.

    GET /api/post/random: Get random posts from database. It returns an array of 9 Post objects.

    GET /api/post/owned: Get all posts owned by the current login user. Login needed. It returns an array of Post objects.

    GET /api/post/:id: Get the post whose post ID is id. It returns a Post object.

    PUT /api/post/like/:id: Like the post whose post ID is id. Login needed. It returns the updated Post object.

    PUT /api/post/dislike/:id: Cancel the like of the post whose post ID is id. Login needed. It returns the updated Post object.

    DELETE /api/post/:id: Delete the post whose post ID is id. Login needed.

Comment Endpoints

    POST /api/comment/:placeId: Create a new comment under place whose ID is placeId. Login needed. It returns a Comment object.

    Request body:

    Required: {userId: ObjectId, content: String}

    GET /api/comment/:placeId: Get all comments based by place ID. It returns an array of Comment objects.

    DELETE /api/comment/:id: Delete the comment whose ID is id. Login needed.