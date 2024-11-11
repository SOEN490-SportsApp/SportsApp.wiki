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





