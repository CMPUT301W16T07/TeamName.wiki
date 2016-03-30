###  **_Sessions_**
US 01.01.01  
As an owner, I want to add a session in my sessions, each denoted with a clear, suitable description.  

* **Use Case Name:** AddSession
* **Participating Actors:** Owner
* **Goal:** Add a new session to the list of previously existing sessions. Shows a description of the session. 
* **Trigger:** Owner presses the "Add New Session" button option from the things screen.
* **Precondition:** Owner knows the name and description of session. 
* **Postcondition:** On success, session is shown in list of sessions, along with it's description.
* **Basic Flow:**  
 1 - Owner chooses "Add New Session" button.  
 2 - System takes owner to a new screen, prompting for new session title and description.   
 3 - Owner enters title and description.  
 4 - System checks to see if all input fields are filled.   
 5 - Owner then chooses to submit new session.  
 6 - System saves session object to the list of existing sessions held by this owner and uploads to elastic search.        
 7 - System returns to screen containing list of sessions, with new session shown.   
* **Exceptions:**  
 4 - If input fields are not completely filled in then return to step 2 and don't allow user to save.   
 6 - If application cannot connect to server then a local copy is saved and it will upload when app connects next.
 
***

US 01.02.01  
As an owner, I want to view a list of all my sessions, and their descriptions and statuses.
* **Use Case Name:** ViewSessions
* **Participating Actors:** Owner
* **Goal:** Owner sees a list of their posted sessions, along with their description and bidding status. 
* **Trigger:** Owner presses "My Sessions" button from the top menu tabs.
* **Precondition:** None, even if there aren't any owned sessions, the following screen will be shown.  
* **Postcondition:** On success, a screen displaying all the owners sessions, along with their description and status are shown.
* **Basic Flow:**   
 1 - Owner chooses "My Sessions" button from home screen.   
 2 - System takes owner to a new screen, displaying list of sessions posted by the owner.   
* **Exceptions:**  
 2 - If there aren't any sessions to show, the list will be empty. 

***

US 01.03.01   
As an owner, I want to view one of my sessions, its description and status.
* **Use Case Name:** ViewOneSession
* **Participating Actors:** Owner
* **Goal:** Owner sees a specific tutor session post, along with its description and status. 
* **Trigger:** Owner presses on the specific session from the list of My Sessions.    
* **Precondition:** The owner knows the name of the session they would like to see.   
* **Postcondition:** On success, a screen displays the session along with it's description and status.
* **Basic Flow:**   
 1 - From the My Sessions view, the user clicks on a specific session item in the list.    
 2 - System takes owner to a new screen displaying the session post along with it's description and status.   

***

US 01.04.01   
As an owner, I want to edit a session in my list of sessions.
* **Use Case Name:** EditOneSession
* **Participating Actors:** Owner
* **Goal:** Owner edits an existing session.
* **Trigger:** Owner presses on the "Edit" button.
* **Precondition:** The owner was in the screen associated with ViewOneSession and knows which fields to edit. The session must exist already. 
* **Postcondition:** On success, the edited information is shown accurately in the list of sessions.
* **Basic Flow:**     
 1 - From the view of ViewOneSession, the user clicks on a the "Edit" button.   
 2 - System takes owner to a new screen displaying the session along with it's description and status in editable fields.    
 3 - The owner makes the changes and chooses "Save" when satisfied with the changes.
 4 - System saves the edited session and uploads the change to elastic search.     
 5 - System returns to the ViewOneSession view, with proper changed information.     
* **Exceptions:**     
 3 - If input fields are not completely filled in then return to step 2 and don't allow user to save.
 4 - If app cannot connect to server then the session is saved locally and will upload when app connects next.
 
***

US 01.05.01   
As an owner, I want to delete a session in my sessions.   
* **Use Case Name:** DeleteOneSession
* **Participating Actors:** Owner
* **Goal:** Owner deletes an existing session.
* **Trigger:** Owner presses on the "Delete" button.
* **Precondition:** The owner was in the screen associated with ViewOneSession and knows which session to delete. The session must exist already. 
* **Postcondition:** On success, the session no longer exists anywhere.
* **Basic Flow:**   
 1 - From the view of ViewOneSession, the user clicks on the "Delete" button.   
 2 - System prompts user to confirm that they would like to delete the session.   
 3 - The owner choose's "Confirm".   
 4 - System removes the session from file, and removes session from elastic search. 
 5 - System returns to the My Sessions, and the deleted session will no longer be in the list.    
* **Exceptions:**     
 3 - If user clicks "Cancel" then prompt closes and returns to the ViewOneSession view.   
 4 - If app cannot connect to server then the file with deleted session is saved locally and will upload changes when the app connects next.

***

###  **_Status_**

US 02.01.01  
As an owner or borrower, I want a thing to have a status of one of: available, bidded, or booked.   
* **Use Case Name:** ViewStatusOfSession
* **Participating Actors:** Owner, Borrower
* **Goal:** Show the Owner/borrower the status of the object.
* **Trigger:** When an Owner puts the thing up for bidding or when a Borrower bids on a thing or when a Borrower successfully books a session.
* **Precondition:** When the status has to switch to borrowed/bidding, the thing has to have been created already.
* **Postcondition:** The status is being displayed.
* **Basic Flow:**   
 1 - Owner/Borrower is viewing the view ViewSessions.   
 2 - All the sessions in the view are showing the status.   
 3 - The Borrower clicks the session they want to bid on. A new window pops up with the information of the session.   
 4 - When the Borrower clicks the "Bid" button, the status changes to "Bidding"   
 5 - When a bid is accepted, the status changes to "Booked".   
* **Exceptions:**   
 3 - If clicks cancel on the new window, then it returns back to the view ViewSessions   
 
***
###  **_User Profile_**

US 03.01.01   
As a user, I want a profile with a unique username and my contact information.   
* **Use Case Name:** CreateProfile
* **Participating Actors:** A user
* **Goal:** Creates a unique username with the contact information.
* **Trigger:** User clicks "Register" button.
* **Precondition:** User does not already have a profile.
* **Postcondition:** User gets a new profile with a unique username with the users contact information
* **Basic Flow:**   
 1 - User clicks "Sign In/Register"   
 2 - Then clicks "Register"   
 3 - User enters username and contact information.   
 5 - When they have selected a unique username we add them to a list of users.   
 6 - Back to main menu.   
* **Exceptions:**    
 2 - If they click cancel on the register, back to Sign In/Register screen  
 3 - If name taken we inform the user to use a different username.   

***

US 03.02.01   
As a user, I want to edit the contact information in my profile.   
* **Use Case Name:** EditProfile
* **Participating Actors:** A user
* **Goal:** Edits the contact information.
* **Trigger:** User clicks "Edit Profile" button.
* **Precondition:** User already has a profile.
* **Postcondition:** User's contact infomation updated.
* **Basic Flow:**   
 1 - User clicks "Sign In/Register"   
 2 - Then signs in with their information.   
 3 - User than clicks "My Profile" button.   
 4 - User clicks "Edit Profile"   
 5 - Edits the information that needs to be eddited.   
 6 - Clicks "confirm"   
 7 - Information gets updates and brings you back into the main menu.   
* **Exception:**   
 5 - If they click cancel, then back to my profile without changed info.   

***

US 03.03.01   
As a user, I want to, when a username is presented for a thing, retrieve and show its contact information.   
* **Use Case Name:** ShowContactInformation
* **Participating Actors:** A user
* **Goal:** When presented with a username for a thing. Show contact information
* **Trigger:** Click on the username presented.
* **Precondition:** A username is presented to the user.
* **Postcondition:** You see all the information of the user.
* **Basic Flow:**   
 1 - A username is presented to you.   
 2 - When you click on the username another window pops up with the other users contact information.   
 3 - When they click the "Done" button or go back then they will be brought back to the page where they clicked the username.   

***

###  **_Searching_**
 
US 04.01.01

As a borrower, I want to specify a set of keywords, and search for all things not currently borrowed whose description contains all keywords.
* **Use Case Name:** SearchNotBorrowedThings
* **Participating Actors:** A Borrower
* **Goal:** Get a list of all things containing keywords that are not currently borrowed.
* **Trigger:** User clicks the Search Button.
* **Precondition:** The user must know the keywords that will be searched for.
* **Postcondition:** On success a list, of all things that have matching keywords in the description will be created.
* **Basic Flow:**   
 1 - User clicks the Search button.   
 2 - System brings up field to enter text.   
 3 - User enters the keywords to be searched.   
 4 - System searches through all not currently borrowed things.   
 5 - System creates a list of not currently borrowed things with words in description that match keywords.   
* **Exceptions:**   
 4.1 - No Things matching search are found    
 4.2 - Return to main screen   

***
 
US 04.02.01

As a borrower, I want search results to show each thing not currently borrowed with its description, owner username, and status. 
* **Use Case Name:** ViewSearchResults
* **Participating Actors:** A Borrower.
* **Goal:** Display a scroll-able list of search results that shows owner username, description and status.
* **Trigger:** User searches keywords.
* **Precondition:** Things with matching keywords must exist.
* **Postcondition:** List of things with description, status, owner username displayed.
* **Basic Flow:**
 1. List of matching things is returned.
 2. System gets status, owner username and description for each thing in list.
 3. System displays information.

***

###  **_Bidding_**
 
US 05.01.01

As a borrower, I want to bid for an available session, with a monetary rate (in dollars per hour).

* **Use Case Name:** BidForSession
* **Participating Actors:** A Borrower
* **Goal:** Enter a bid in dollars per hour on a specific, available session. Have this bid be pending.
* **Trigger:** User clicks the specific session from a list of search results.
* **Precondition:** The student must know the session they wish to bid for. It must be listed in search results and available for bidding.
* **Postcondition:** On success, the search results will be shown with updated descriptions and statuses.
* **Basic Flow:**
 1. From the view of ViewSearchResults, the user clicks on the "Bid" button.
 2. System brings up field to enter bid amount in dollars per hour.
 3. User enters their bid amount.
 4. User presses the "Submit Bid" button.
 5. System returns to ViewSearchResults view, with an updated "pending" status for the thing that was just bid on.
 6. System sends push notification to tutor of session notifying them of new bid (see US 05.03.01).
* **Exception:**  
 1. Student bids on a session at a monetary rate.
 2. Tutor accepts the bid.
 3. Student does not have or will not pay monetary amount
 4. Tutor will set thing to available again and await a different bid.

***

US 05.02.01

As a borrower, I want to view a list of sessions I have bidded on that are pending, each thing with its description, owner username, and my bid.

* **Use Case Name:** ViewPendingBids
* **Participating Actors:** A Borrower
* **Goal:** Borrower sees a list of sessions they've bid on that are pending, along with information about each session (owner and description) and the bid amount (in dollars per hour).
* **Trigger:** User clicks the "My Bids" button from the home screen.
* **Precondition:** None. The screen will be shown even if the user has no pending bids.
* **Postcondition:** On success, the list of pending bids will be shown.
* **Basic Flow:**
 1. User clicks on the "My Bids" button on the home screen.
 2. System takes user to a new screen showing their list of pending bids.

***

US 05.03.01

As an owner, I want to be notified of a bid.

* **Use Case Name:** ReceiveBidNotification
* **Participating Actors:** An Owner
* **Goal:** Owner receives a push notification that one of their sessions has received a new bid.
* **Trigger:** Some user bids on an available session that is owned by owner.
* **Precondition:** The owner must have at least one available session that other users can bid on.
* **Postcondition:** On success, the user's list of sessions with bids will be updated the next time they view it.
* **Basic Flow:**
 1. Some borrower places a bid on an available session owned by owner (see US 05.01.01).
 2. System sends push notification to owner informing them of new bid.
* **Exception:**  
 1. One of the owner's sessions receives a bid.
 2. Owner had notifications turned off on their device.
 3. No notification is able to be sent possible error.

***

US 05.04.01

As an owner, I want to view a list of my sessions with bids.

* **Use Case Name:** ViewSessionsWithBids
* **Participating Actors:** An Owner
* **Goal:** Owner sees a list of owned sessions with pending bids.
* **Trigger:** Owner clicks on the "Bids on My Sessions" button on the home screen.
* **Precondition:** None. The screen will be shown even if the user has no sessions with bids.
* **Postcondition:** On success, the user's list of sessions with bids will be shown.
* **Basic Flow:**
 1. User clicks on the "Bids on My Sessions" button on the home screen.
 2. System takes user to a new screen showing their list of sessions with bids.
* **Exception:**  
 1. User switches to activity to view list of sessions.
 2. No sessions with bids currently available.
 3. Displays empty list. 

***

US 05.05.01

As an owner, I want to view the bids on one of my sessions.

* **Use Case Name:** ViewOneSessionWithBids
* **Participating Actors:** An Owner
* **Goal:** Owner sees a list of pending bids on one of their sessions with bids.
* **Trigger:** Owner clicks on the specific session from their list of sessions with bids.
* **Precondition:** The owner knows the session they want to view bids for, and this session must be in their list of sessions with bids.
* **Postcondition:** On success, the screen displays a list of bids placed on the session.
* **Basic Flow:**
 1. From the ViewThingsWithBids view, the user clicks on a specific session.
 2. System takes user to a new screen showing all the bids placed on that session.
* **Exception:**  
 1. User opens activity to view bids on session.
 2. No bids currently on session.
 3. Displays an empty list of bids.   

***

US 05.06.01

As an owner, I want to accept a bid on one of my sessions, setting its status to borrowed. (Any other bids are declined.)

* **Use Case Name:** AcceptBidOnSession
* **Participating Actors:** An Owner
* **Goal:** Owner accepts a bid placed on one of their sessions, which sets its status to borrowed and automatically declines any other pending bids on that thing. The status of the bid that was accepted is set to accepted.
* **Trigger:** Owner clicks on the "Accept Bid" button from their list of bids on some session.
* **Precondition:** The owner knows the bid they want to accept, and this bid must be in the list of bids for some session.
* **Postcondition:** On success, the session has a status of borrowed, the accepted bid has a status of accepted, and all other bids on this session have a status of declined.
* **Basic Flow:**
 1. From the ViewOneThingWithBids view, the user clicks "Accept Bid" on a specific bid.
 2. System prompts user to confirm that they would like to accept the bid.
 3. The owner chooses "Confirm."
 4. System sets session's status to borrowed, and sets the status of all other bids on that session to declined.
 5. System returns user to updated ViewSessionsWithBids view.

***

US 05.07.01

As an owner, I want to decline a bid on one of my sessions.

* **Use Case Name:** DeclineBidOnSession
* **Participating Actors:** An Owner
* **Goal:** Owner declines a specific bid placed on one of their sessions, which sets its status to declined.
* **Trigger:** Owner clicks on the "Decline Bid" button from their list of bids on some session.
* **Precondition:** The owner knows the bid they want to decline, and this bid must be in the list of bids for some session.
* **Postcondition:** On success, the bid has a status of declined.
* **Basic Flow:**
 1. From the ViewOneSessionWithBids view, the user clicks "Decline Bid" on a specific bid.
 2. System prompts user to confirm that they would like to decline the bid.
 3. The owner chooses "Confirm."
 4. System sets the status of the bid to declined.
 5. System returns user to updated ViewOneSessionWithBids view. If there are no longer any bids on this session, the system returns user to updated ViewSessionsWithBids view instead.   

***

###  **_Borrowing_**

US 06.01.01

As a borrower, I want to view a list of sessions I am borrowing, each thing with its description and owner username.

* **Use Case Name:** ViewBorrowing
* **Participating Actors:** A Borrower.
* **Goal:** Display a scroll-able list that shows owner username and description.
* **Trigger:** User clicks the Borrowing Button
* **Precondition:** User must be signed in
* **Postcondition:** List of sessions with description and owner username displayed.
* **Basic Flow:**
 1. Borrower clicks the Borrowing button.
 2. System gathers a list of all sessions being borrowed by the User.
 3. System gets the owner name and description for all the sessions.
 4. System displays a list of all sessions currently being borrowed along with the owner username and description.   
* **Exception:**  
 1. User presses button to view the sessions they are borrowing
 2. Device loses connectivity 
 3. Exception is thrown as no items can be fetched from server
 4. Returned to main activity
 
***
 
US 06.02.01

As an owner, I want to view a list of my sessions being borrowed, each sessions with its description and borrower username

* **Use Case Name:** ViewMySessionsBorrowed
* **Participating Actors:** An Owner
* **Goal:** Display a scroll-able list that shows borrower username and description.
* **Trigger:** User clicks the Being Borrowed Button
* **Precondition:** User must be signed in
* **Postcondition:** List of sessions with description and borrower username displayed.
* **Basic Flow:**
 1. Owner clicks the Being Borrowed button.
 2. System gathers a list of all sessions being borrowed by others.
 3. System gets the borrower name and description for all the sessions.
 4. System displays a list of all sessions currently being borrowed along with the borrower username and description.   

***   
   
###  **_Returning_**
US 07.01.01   
   
As an owner, I want to set a borrowed session to be available when it is returned.    
  
* **Use Case Name:** SetReturnedToBorrow
* **Participating Actors:** An Owner
* **Goal:** When an object is returned gives option to set it to available status
* **Trigger:** A sessions is set to returned status
* **Precondition:** User must be signed in and object must be in borrowed status
* **Postcondition:** status is set to available
* **Basic Flow:**
 1. Owner clicks borrowed session
 2. System prompts user to set status as available or remove session from user profile
 3. System sets status of session to available
 4. System returns to list of user sessions     
* **Exception:**   
 1. The owner is prompted to set available or remove the session
 2. The device crash/dies/loses connectivity
 3. The session is set back to returned status
 4. User must redo the process          
***   
   
###  **_Off-line_**
US 08.01.01   
As an owner, I want to define new sessions while offline, and push the additions once I get connectivity.   
   
* **Use Case Name:** OfflineDefinitions
* **Participating Actors:** An Owner
* **Goal:** to edit sessions while off line and then upload to changes when back on line
* **Trigger:** User selects edit session
* **Precondition:** User must be not connected to on-line services
* **Postcondition:** new edited session is uploaded to listings
* **Basic Flow:**
 1. Owner clicks owned session   
 2. System prompts user to edit session
 3. User edits the thing and saves edit
 4. System stores edit until connectivity is restored   
 5. System pushes edit to on-line listing when connected 
* **Exception:**   
 1. User deletes cache or where the new edit is saved    
 2  When app attempts to push to on-line services could cause error  

***   
   
###  **_Photographs_**
US 09.01.01   
As an owner, I want to optionally attach a photograph to a thing of mine.   
   
* **Use Case Name:** AddPhotoOfSession
* **Participating Actors:** An Owner
* **Goal:** To optionally add a picture to a session.
* **Trigger:** User captures a photo while adding or editing a session.
* **Precondition:** User must be signed in.
* **Postcondition:** Photo is added to the Session.
* **Basic Flow:**
 1 - User clicks Add New Session (under MySessions) or Edit (under ViewOneSession).      
 2 - User clicks "Take New Photo" button.
 3 - User takes a picture.
 4 - User finishes editing the rest of the session.
 5 - User clicks Save.
 6 - System adds photo to the Session.
* **Exception:**   
 3 - There is no camera 

***

US 09.02.01   
As an owner, I want to delete any attached photograph for a Session of mine.     
   
* **Use Case Name:** DeletePhoto
* **Participating Actors:** An Owner
* **Goal:** To delete a photo from a Session
* **Trigger:** User selects Edit and chooses Delete Photo
* **Precondition:** User must be signed in. Session with photo must already exist.
* **Postcondition:** Photo is deleted from session.
* **Basic Flow:**
 1 - User clicks Edit under ViewOneSession.  
 2 - User clicks Delete Photo.
 3 - System removes photo from Session.
 4 - User clicks Save

***

US 09.03.01   
As an owner or borrower, I want to view any attached photograph for a thing.   

* **Use Case Name:** ViewPhoto
* **Participating Actors:** An Borrower
* **Goal:** To display the photo associated with the session
* **Trigger:** User selects one session to view
* **Precondition:** Session must have a photo
* **Postcondition:** Photo is displayed
* **Basic Flow:**
 1 - User clicks a session from the Available Sessions list.      
 2 - System shows session with details shown
 3 - User clicks on View Image
* **Exception:**   
 3 - There is no image attached to the given session   

***

US 09.04.01   
As a sys admin, I want each photograph to be under 65536 bytes in size  

* **Use Case Name:** CompressPhoto
* **Participating Actors:** System Admin, Owner
* **Goal:** Ensure that each photo is less then 65536 bytes.
* **Trigger:** Owner tries to upload photo.
* **Precondition:** Owner has photo.
* **Postcondition:** Photo is under 65536 bytes.
* **Basic Flow:**
 1. User chooses to add a photo.
 2. System checks size of photo.
 3. System compresses photo to 65536 bytes or less.
 4. System continues with adding session process.

   
###  **_Locations_**
   
US 10.01.01 (added 2016-02-29)   
As an owner, I want to specify a geo location on a map of where to receive a thing when I accept a bid on the thing.   
   
* **Use Case Name:** Receive_location   
* **Participating Actors:** Owner   
* **Goal:** Mark location on a map of where you are located when Owner accepts a bid.   
* **Trigger:** Owner accepts a build   
* **Precondition:** Owner has a thing and location   
* **Postcondition:** location is marked on a map   
* **Basic Flow:**   
 1 - Owner accepts a bid on a thing   
 2 - System changes thing status of thing   
 3 - System displays map and prompts user to select location of where to receive bid    
 4 - Owner selects location on map   
 5 - System saves location for that thing    
   
US 10.02.01 (added 2016-02-29)    
As a borrower, I want to view the geo location of where to receive a thing I will be borrowing.   

* **Use Case Name:** View_Location  
* **Participating Actors:** borrower   
* **Goal:** View location on a map of where to get thing   
* **Trigger:** borrower selects location on a borrowing object 
* **Precondition:** borrower has a bid that was accepted by owner   
* **Postcondition:** viewing map of location of thing.  
* **Basic Flow:**   
 1 - Borrower selects location of an item they bid on   
 2 - System gets coordinates of the thing   
 3 - System displays map with the coordinates from thing    


  

***

**Test cases for all these requirements can be found at [this link](https://github.com/CMPUT301W16T07/TeamName/blob/master/TutorTrader/app/src/androidTest/java/com/teamname/tutortrader/TutorTraderActivityTest.java).**