### Description
This is a visual dependency road map with refined requirements that make it easy to follow the project's progress.

#### Map
![image](https://github.com/user-attachments/assets/48025e32-cad9-463d-bef9-ffbb5a07188f)

#### Refined Requirements (until point #5, as in 1/12/2025)
## 1. User Profiles	
- The user must be able to register either via e-mail or username and password or via Single Sign-On (SSO). 
- The user should be able to login via e-mail/username and password.
- The user should be able to log in using Single Sign-On (SSO) using Google, Apple, Facebook, or Microsoft as providers.
- A user must be able to create a profile after successful registration.
- A user must be able to reset their password using their email.
- A user must be able to see their profile on a specific page.
- A user must be able to edit their profile information.
- A user must be able to delete their account.
- **A user must be able to share their profile via QR code**
- A user must be able to see all their active events and history of past events.
- The user's active and past events should include the event name and the event date.
- **A user must be able to see their received invitations to events, through a page on the application, through push notifications and through emails.**
- **A user must be able to see their sent invitations to events through a page on the application.**
- **A user must be able to view other user profiles for their details (Attributes, current and past public activities)**
- Users can endorse each other with predefined positive badges that can be given on endorsement.
- Users should be able to see the list of friends.
- Users should be able to send friend requests using usernames.
- Users should be able to accept friend requests.
- Users should be able to decline friend requests.
- Users should be able to see their received friend requests.
- Users should be able to see their sent friend requests.
- Users should be able to cancel their sent friend requests.
- Users should be able to unfriend someone.
## 2. Event Management
- The users can create events for all users to attend.
- The event creation should include the following options private, invitees, participants, location, date, duration, status (open, closed, canceled, finished), sport, availabilities (# of players needed, available spots), desired skill level.
- The user should be able to update an event.
- Any update of an event must notify its participants of the changes via push notifications.
- A public event must have the option of enforcing a skill level requirement or not.
- A private event must not have the option of enforcing a skill level requirement or not.
- The user can cancel an event he created notify its participants of the cancellation.
- Once the maximum number of players is reached, the event should be closed for sign up and all users notified.
- **The user gets location or skill (or both) based suggestions of available players near the event.**
- **A user must be able to share events they create via QR code.**
- Each event created can optionally have a team creation tool.
- After creating an event, the user can choose to have the application invite matching players.
- Users should be able to cancel an event they created.
- Users should be able to view an event that are publicly available or the ones they are whitelisted to.
- Users can join an event if conditions are met.
- Users should be able to join an event waitlist within a cutoff time if the event is full.
- Users can leave an event.


## 3. Event Browsing & Suggestion
- The user can search active events based on skill level, location, and availability of the event.
- Users should receive suggestions of events sorted from closest to furthest.
- The dashboard must contain suggestions of activities based for the user based on location and skill.
-  The user will receive a reminder 24h before the event.
- Users get location specific suggestions for the nearby events to join or create.
- Users will have access to their current location to boost search.
- User should receive address recommendations when they search for a location.

## 4. In-App Communication	
- Users can communicate with friends via direct messaging.
- Events should have a group chat for the participants to converse.
- Users can post photos on event pages after finishing or in preparation to increase community reach.
- Users can like events.
## 5. Tournaments creation 	
- The users are offered a template according to the number of teams that participate in the tournament, creator organizes and participates in tournaments for various sports.
- Tournaments only start when the seats are full
- Has to acquire the players (or players register for tournament) 
- Organizers can create 1v1 tournaments on a specific date, and location (no teams are necessary, only participants) 
- Event organizers will enter the results while/after the event is over
- send notifications to creators to update the scores of the match after completing the event

## 6. Tournaments metrics
- Track rankings, individual performance, and key stats such as goals, assists, and overall performance.
- View leaderboards to see top-ranked players and teams.
- Update User profile permanetly with metrics from the tournament
- The match making rating is exclusive to Tournaments
- The algorithm will update their estimation using (wins or loss from each game, goals difference between teams)
- the algorithm should eventually accurately describes the players level
- the results should be simplified to the players as (noob, amateur, pro)

