# Meeting Minutes - 30/10/2024:
All attended: Joud, Khalil, Nico, Monica, Youssef

Updates: 
- Joud: database model - study the framework
- Khalil: Worked on the software architecture diagram and GitHub roadmap for planning 2 iterations ahead. Assigned risks and priorities for issues.
- Youssef: Worked on risk assessment document, and event flow diagram.
- Monika worked on the event flow diagram

Needs to update the description of 1.3 and 1.1 as there:
* 1.1 login with SSO (google only), or manual login with username and password SP => 8
* 1.3 create profile for the player (after they already signed up) SP => 5
* 1.?? Sign up for the application using sso (google) or manually using email and password SP => 8
* 1.?? Create a homepage for the application => 5 M

Everyone pick their user story on github

Action item: 
* Add the new issue for the sign up to github (Khalil)
* Research UI libraries for prebuilt component
* Install jest independently for testing 

# Meeting Minutes- 6/11/2024
November 6th 
Attendees: Monica, Youssef, Nico, Joud, Khalil

ESLint: format prettier to stick to the lint rules set up by Nico (checkout prettier eslint)

Member updates:
* Joud
  * AxiosInstance: update the directory to have all the tests in ClientApp/__test __ which includes the __mocks__ 
  * Started profile page UI
* Monica
  * Homepage UI start 
  * Navigation bar to home
  * Profile icon
* Nico
  * Finished the login UI
  * Need to confirm the model of the user 
  * Backend connection
* Khalil
  * Finished the create account page UI → update: need to change some UI layout
  * Still need to connect to backend
  * Made tests
* Youssef
  * Finished creating the login page.
  * Created tests for login.
  * TODO: axios

* Actions:
  * Discuss with backend profile attributes (need to include more: location, preferred sports,)
  * Put the image for the profile page as 
  * Khalil: talk to Walid concerning the search/viewing separation in the user stories
  * Everyone: update their user stories
  * Joud: update meeting minutes for past meetings


* Workflow for iteration 1
  * Login → Homepage
  * Login → Register → Profile Preferences → Home page
  * Home page → Profile page



# Meeting Minutes- 20/11/2024

Updates: 
Khalil:
  - Finished the responsiveness task
  - Class with 4 methods in centralization: vertical and horizontal scale, moderate vertical and horizontal scale. Pick during UI dev. 
  - Demo for the work done on responsiveness for the team
  - Updated the login and the registration pages with responsiveness 
Joud:
  - Finished up token storage persistence upon login
  - Require edge cases to be handled for closing the app
  - Should write tests for authcontext 
  - Fix some recorded bugs 
Monica:
  - updated the figma for home page
  - Finished the UI for edit profile
Nico:
  - Registering a profile after registration
  - Most of the UI done with some minor cleanups
  - Access to endpoint is awaiting backend update for the model
  - Potentially work with json server
Youssef:
  - Settings page UI done
  - Require a setting User Story to be made for the settings page
  - Pages done: languages, 

Action Items: 
  - Discuss the storage for 
  - Discuss Swagger for endpoint tests
  - Create a User Story for the settings (Nico)
  - Bug noticed (pressing on register now, the eyes on the password doest work on both perhaps the copy-paste of the password hiding) (Khalil to open a bug).
  - Discuss with Walid

Notes: 
  - AsyncStorage: slow, unsecure, slowest.
    - Alternative: SecureStore workaround the size limitation of the token.
    - Make research for securestorage.

# Meeting Minutes- 27/11/2024

Team updates: 

  - Nico: 
    - Finish the PR 
    - Suggested to fetch all the user information upon login to keep in a state management right away without landing on a page that requires the information.
    - Workflows:
      - Refused ones
         - Register → login (token) → create profile
         - Register (with registeredId) → create profile → login 
         - Register -UserId → (internal login access token) create Profile (internal logout) →  external login
      - Accepted one:
         - Register account → (under the hood login) → register profile (updated?) → home
    - Will push the code as is for now, and once Redux is implemented will update with an internal login after registering an account to get access tokens.

  - Khalil: 
    - Switched to SecureStore form Async storage
    - Refactored AxiosInstance with optimized error handling (removed the bug that was returning constant 401 error response regardless what the error is)
    - Future task to work on Redux 
    - Discussed Redux mechanisms

  - Monica:
    - Edit profile (api integrated) 
    - Review required 
    - Fetched the existing information
    - Used to patch to update
    - Ready to push

  - Joud:
    - Persisted the tokens now (both access and refresh equally, logic is a bit flawed)
    - Need to speak with Walid regarding reducing the refresh token (khalil to be included)

  - Yousef: 
    - Finished the task from the previous iteration and started the PR
    - Needs to finalize the PR review
    - Routing comment review: file-based routing discussion

  - Todo: 
     - rebase with monica, confirm the login/register
     - Test review with khalil
     - Khalil and Youssef discussion regarding the routing

# Meeting Minutes- 4/1/2025

Team Updates
  - Youssef:
    - Create event feature almost done. Need to modify small parts of the current UI. also, need to add a field for specifying required skill level.
  - Nico:
  - Khalil:
    - This sprint finished the implementation of redux and some refactoring for better maintainability and organization.
    - Met with Walid, and Nico to refine requirements and redo the dependency graph. Link to wiki: //TODO
  - Joud:
    - Updating the profile page to be full stack (remove the json server crap)
    - Finishing up previous task for spamming the user with in app notifications to verify their email address
    - Small collaborations with the team to fix and update some issues
  - Monica:
    - updated edit profile and will create a new PR

  - Task assignments and task poker
    - Joud
      - Badges for players: 5 points
      - Event cards in the profile page limit to 5 based on the date: 3 points
      - Event cards in the FYP: 5 points
      - (old) finalizing profile page
      - (old) spamming user to verify email

  - Khalil
    - Cards page after clicking event: 8 points

  - Youssef
    - Update event fields: 5 points (done separately from event pages (khalil’s work), meaning it will include a simple access to events through a button - shared under the table functionality with Monica’s task to find events but different UI probably)

  - Monica
    - search bar in home page: 8 points (quality UI can be recycled for other search functionality)
    - Delete your own profile: 2 points


  - Nico: 
    - Change your password: 8 points
    - SDK migration: 51 -> 52

ALL WILL DO FIGMA FIRST AND THEN PITCH IT TO THE TEAM



# Meeting Minutes: 27/01/2025
  - Talking points
    - Users that create an event should automatically to be in the event in the backend, and remove the option to join an event if the user is the creator of the event (Khalil)
    - Google address lookup (yousfino) 
    - Create event time selection more user friendly (yousfino)
    - Finish up the list for user events (events created by a user should have the delete option)
    - Pagination on the home page event feed (Joud)
    - Revamp the homepage design to not include just the feed and have more appealing
    - Delete the user profile (endpoint ready) (Monica)
    - When you find a profile after searching it, clicking on the card takes you to their profile (khalil)
    - Finish up the friends’ list on the profile page (Joud)
    - Delete event option on the event page however it is accessed, ONLY the user is the owner of the event(Monica)
    - Research into SSO sign in/register and update the team (Nico)
    - QR code to share profile and events (Nico)


  - General Sprint Planning: 
    - Sprint 8: 
      - MUST finish the event (join, leave, delete, search, browse on all different pages) related and user (search, find, add friend request, unfriend, view profile, give badges?) related interactions.
    - Sprint 9: 
      - Messaging
    - Sprint 10: 
      - Notifications
    - Sprint 11: 
      - Clean up and polishing and debugging



