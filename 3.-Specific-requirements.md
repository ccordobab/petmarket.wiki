# 3.1 External interfaces

- Google authentication system for login and user registration.
- Firestore database, included in the Firebase package.

# 3.2 Functions

- A user must be able to enter the platform and hit the button for the list of nurseries, whether they are registered or not.
- A user must be able to press the button to search for a sitter for their pet, being registered in the application.
- A registered user must be able to enter the system with their email and password.
- If the user is not registered, the application must allow them to register in the system with some data such as: ID, location, telephone, username, email, name and age.
- When a registered user likes a nursery, they must be able to click on a button that redirects them to contact it.
- The system must be able to give recommendations on daycare centers to the user based on their location.
- The system must be able to provide caregiver recommendations to the user based on their location.
- The system must allow the user to log out whenever they want.
- The user must be able to enter data into a search engine and have it filter the results that contain that text string.
- El sistema debe poder enviarle notificaciones especificas o generales al usuario.
- A registered user must be able to initiate a chat or call with another registered user to discuss a pet that is up for adoption.
- A user will be able to edit her profile.
- A user will be able to edit the data of her nursery.
- A user will be able to edit the details of their pet care manner and terms.
- A user must be able to recover their password in case they have forgotten it.
- The system should allow registered users to delete their account by following a few steps.
- The system should allow documents to be sent via chat, to make it easier for people to carry out procedures between nurseries.
- The system should allow documents to be sent via chat, to make it easier for people to process with caregivers and walkers to give them specifications.
- Users will be able to rate and comment on the nurseries.
- Users will be able to rate and comment on sitters or walkers.
- A sitter can refuse or take a service from a pet whether they want to or not, like Uber does.

# 3.3. Usability requirements

- Stability and scalability of the application.
- Number of users.
- Adaptation time when a new user uses the app.
- Average interaction time in the application. Number of requests made to the application.
- Number of users using the application over time.
- Time in which the application will be running without problems.

# 3.4. Performance requirements

- The application should be completely online all the time since it is on the web, and be able to run all the time.
- The app should be able to support 30K-50k users simultaneously, that's what firebase allows daily for free.
- The application shall handle and support the JSON structure information.
- The application must complete the upload of a file or image in less than 5 seconds, if the user meets all the optimal conditions such as: network, a good device.

# 3.5. Logical database requirements

- We need to consider that Firebase is a NoSQL data base, so we need to use the "Collections" that FireStore offer to us, so we need to create and integrate 1 for Users, 1 for Caregivers and finally 1 for the nursery's.
- The info will be save in JSON format.

Example of Users:

<img width="313" alt="Screenshot 2023-08-21 at 2 34 09 PM" src="https://github.com/ccordobab/ProyectoIntegrador1/assets/105470955/ffcf9b20-cbf9-48b2-9854-d93c5a11c58e">

Examples of Nurserys:

<img width="376" alt="Screenshot 2023-08-21 at 5 12 32 PM" src="https://github.com/ccordobab/ProyectoIntegrador1/assets/105470955/36190d4e-247c-48c3-bb00-3822f1ca408f">


# 3.6. Design constraints
- Since the application is intended to be a kind of social network combined with transport platforms that handle massive information, it was decided to use a non-relational database.
- Since the FireBase service provides the start and registration of users through Google and makes everything easier with integration and documentation, it has been decided to make the same use; FireStore has been selected as the database, since the FireBase service offers integration with it.