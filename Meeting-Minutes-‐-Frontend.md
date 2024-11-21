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



