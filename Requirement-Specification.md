Problem Statement

    Trip planners are useful tools for saving time and effort in organizing a trip. They help travelers keep track of their itinerary and stay organized during the trip. However, current trip planners often lack features for traveler-traveler social communications. As a result, people often turn to other platforms for working on travel plans together or finding travel companions. A social-based trip planner application would address this need by offering a collaborative and communicative platform for trip planning and social networking.

Proposed Solution

    Our trip planning application will focus on interactions within and between travel groups. This web application will allow users to create a day-by-day itinerary and invite friends to edit and collaborate on the plan. Members of the same group can add new trip ideas, comment on each other's preferred destinations, and engage in live chat discussions. In addition, the application will simplify expense tracking by calculating shared expenses and managing the budget.

    Beyond group planning, the application will also connect users with other like-minded travelers. The platform will allow users to join other groups with similar travel interests, and allow members to connect and potentially create their own channels for further discussions. Our goal is to not only make trip planning easier but also to facilitate the creation of new travel friendships.

Potential Clients

    Our target clients are all ages of people who are planning to travel and want to simplify the planning process. This includes individuals who want to find travel companions with similar trip interests. Whether you're traveling alone or with friends and family, our trip planning application offers a convenient and user-friendly solution for organizing and sharing your itinerary.

Functional Requirement
must-have

        As a user, I want to create a personal account and profile to record my information.
        As a user, I want to be able to create a travel group by specifying the destination, travel duration, and group size, among other details, when planning a trip so that I could plan the trip efficiently.
        As a user, I want to add my travel companions to an existing travel group I have created so that all group members could collaborate on the trip plan.

        As a user, I want to be able to find potential travel companions based on the similarity of travel interests so that it will alleviate concerns about traveling alone or develop new travel friendships.
        As a user I want to browse other’s travel groups, preview groups’ travel plans so that I can decide whether to apply to join the group to have further discussion.
        As a user, I want to search travel plans based on key words I provided so that I can quickly find my interest.
        As a user, I would like to have a live group chat room with my current trip companions or interested travel groups so that I can have real-time communication for better cooperation and decision-making.
        As a user, I want to create different channels in the travel group to discuss specific plans.
        As a user, after joining a travel group, I want to add/update/delete detailed daily plans such as transportation, accommodations, dining, and sightseeing to the group itinerary so that I can use it as a comprehensive guide to the trip.
        As a user, I want to share files, images within groups so that I can better illustrate my ideas.

        As a user, while on the trip, I would like to keep track of all expenses related to the trip and need assistance in calculating the expenses for each member so that the travel group can have better financial management and easy expense sharing, and they don’t need to use other platforms for in-travel management.
        As a user, I want to make comments or notes to record my travel experience while on the trip so that I can better summarize my trip experience after the whole trip.
        As a user, I have the option to add notes and create checklists to stay organized during the trip so that other members of the group could work together to finish the travel plans and share individual thoughts about the travel plan.

nice-to-have

        As a user, I want to visually mark my trip on a map so that users will have more virtual experience about their trip.
        As a user, I have access to a fast and efficient search function within the app to easily find the information I need so that users will prefer using our app rather than others because they could get more information and feel included in our website platform.
        As a user, I would like to share my travel experience by publishing a blog about it so that other users in our community can see their posts and the user who published the posts will have more reputation in the platform and be more likely to be chosen as travel partners in other potential travel groups.
        As a user, I want to split all bills recorded during the trip so that I can easily manage the bills without reaching out to other platforms.
        As a user, I want to browse other users' travel blog so that I can have more inspiration about my next trip and join potentially interested groups for finding travel partners.
        As a user, I want to rate my travel partners especially those who I meet for the first time so that I can recommend this user to other users or not.
        As a user, I want to have an intelligent assistant to give me advice about my trip so that I can better plan my whole itinerary.

Software Architecture & Technology Stack
Software Architecture

    This project will follow a standard client-server architecture composed of frontend UI and backend REST APIs. Also, the architecture includes a database as data storage. Backend APIs will access the database for CRUD operations. The use of a file storage system is also needed.

    The whole workflow is as below: Users use web UI to send HTTP requests for the services they need to the server. The server takes corresponding operations, e.g., CRUD, and sends the response back to the frontend UI.

Technology Stack

        Frontend language/framework: JavaScript, React
        Backend language/framework: JavaScript - Node.js, Express.js
        Database: MongoDB
        File storage: Firebase
        Testing: Jest

Similar Existing Apps

    The key purpose of our app is to make users have an easier trip each time. A proper trip planner can save users from a rushed and stressful journey. Additionally, we want our app to have more social networking functionality, which means users who are both travel lovers have the chance to connect with each other and travel together at will. The similar apps we have found are Travel Buddy and Steller.

        Travel Buddy: An app allows users to find travel partners with similar interests. Users can chat with each other and determine where to travel together. However, this app owns uncomfortable users who have a totally different and even malicious purpose. Also, it doesn’t have the function to plan your trips.
        Steller: An app allows travel lovers to share and post their stories about some places. Other users who like the posts can connect with those users. It is more like a travel specific Instagram and doesn’t have the functions to plan your trips.

