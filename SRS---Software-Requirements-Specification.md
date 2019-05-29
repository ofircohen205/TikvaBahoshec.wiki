| Req. ID | Requirement Description | Functional / Non-Functional | Epic |
| ------- | ----------------------- | --------------------------- | ---- |
| A1 | The website shall be supported by these browsers: Chrome, Edge, Safari, and Firefox. | Functional | Web Design |
| B1 | The landing page will contain only 2 buttons – "enter chat" and "enter website". | Functional | Web Design |
| B2 | The number of clicks to enter the website will not be over 3 clicks. | Functional | Web Entrance |
| B3 | User-friendly interface – the user will be able to detect the buttons in the landing page. | Non-Functional | Web Entrance |
| B4 | Availability – the website will be available 24/7. | Non-Functional | Web Entrance |
| B5 | Reliability – the website will face over 10K/day entrances or more. | Non-Functional | Web Entrance |
| C1 | The number of clicks to enter the chat will not be over 3 clicks. | Functional | Chat Entrance |
| C2 | When a client is entering the chat, a notification message will be sent to the support rep and admin up to 5 seconds. | Functional | Chat Entrance |
| C3 | After the client presses the ‘enter chat’ button he will have a form where he can enter his name, age and location (if he/she want to).<br>If he/she doesn’t want to enter details he/she enter anonymously. | Functional | Chat Entrance |
| C4 | User-friendly interface – the user (client or donor) will be able to detect which activity he wishes to do on the website. for example - if a client wishes to enter a chat room he will see a large area where the button to enter the chat room will be presented | Non-Functional | Chat Entrance |
| C5 | Availability – the chat will be available 24/7. | Non-Functional | Chat Entrance |
| C6 | Reliability – the website will face over 10K/day entrances or more | Non-Functional | Chat Entrance |
| D1 | The client will write the story in a text input. | Functional | Tell your story |
| D2 | When the client finishes writing the story, he will press the “send” button. | Functional | Tell your story |
| D3 | After the client sends the story, the admin gets an email message that a new story has been sent. | Functional | Tell your story |
| D4 | The stories of the clients will be ordered by date (from the newest to the oldest). | Functional | Tell your story |
| D5 | User-friendly interface - the text input will be easy to use. | Non-Functional | Tell your story |
| D6 | There will be a clear separation between the stories of the clients. | Non-Functional | Tell your story |
| E1 | A link to JGive website for donation will be presented. | Functional | Donate |
| E2 | The link to JGive will be visible and clear. | Non-Functional | Donate |
| F1 | The login sessions will be expired after 1 hour of no use. | Functional | Login |
| F2 | To login, the support rep or admin will concatenate the route ‘/login’ to the URL address. | Functional | Login |
| F3 | The login page will contain ‘username’, ‘password’ and ‘login’ button. | Functional | Login |
| F4 | After the support rep or admin will press the ‘login’ button he/she will be redirected to their profile page. While he waits, a loading icon will appear. | Functional | Login |
| F5 | The login connection will be fast and easy to use. | Non-Functional | Login |
| F6 | If the user forgets the password, he will get an email to reset the password. | Functional | Login |
| G1 | The user will press ‘view history chats’ button and get a list of chats, sorted from the newest to the oldest, depends on his/her permissions. | Functional | View Profile |
| G2 | The view history chats list will be easy to read. | Non-Functional | View Profile |
| G3 | In the user profile a list of clients will be shown.<br>to each client, there will be an ‘edit profile’ button that will open a new tab with a form where the user can modify the update fields. | Functional | View Profile |
| G4 | The clients' list will be easy to read. | Non-Functional | View Profile |
| G5 | After the user presses the ‘view history chats’ button he will have the option to search for a specific chat with filters (name, date, location). | Functional | View Profile |
| G6 | After the user enters the specific filter for searching a chat, a “card” with the results will be displayed clearly. | Non-Functional | View Profile |
| G7 | The user will have a list of when he logged in. | Functional | View Profile |
| G8 | When the user will press the ‘ready for chat’ button he will get a notification when a client enters a chat room up to 5 seconds. | Functional | View Profile |
| G9 | The user will have an option to change password. | Functional | View Profile |
| G10 | Only the admin has the authority to create/delete a support rep user.<br>To add a new support rep user a new tab with a form will be opened.<br>To remove an existing support rep user, a button ‘delete support rep’ will appear next to the list of the support rep. | Functional | View Profile |
| G11 | After the admin gets an email that a new story has been written he will enter ‘manage client stories’ via his/her profile.<br>Afterward, the admin will get 2 lists:<br>1.the stories that are published.<br>2.the stories that haven’t been published yet (waits for approval).<br>After the admin approves the story, he will click on ‘confirm’ and the story will be published. | Functional | View Profile |
| G12 | The admin will have access to upload/delete/modify photos that will appear in the about page. | Functional | View Profile |
| G13 | The admin will have access to upload/delete/modify information about the association that will appear in the about page. | Functional | View Profile |
| I1 | The transition in the slideshow of the photos will be smooth. | Non-Functional | Information about the association and the phenomenon |
| I2 | A list of events of the association will be shown sorted by date. | Functional | Information about the association and the phenomenon |
| J1 | In chatting, every 30 seconds there will be autosave to DB. | Functional | Chatting |
| J2 | In chatting, the color of the support rep name will be in another color than the client. | Non-Functional | Chatting |
| J3 | The support rep/admin must be logged in and available to chat (via ‘ready to chat’ button) to chat with a client. | Functional | Chatting |
| J4 | The support rep/admin must create a client profile at the end of the chat via ‘create profile’ button. | Functional | Chatting
| J5 | Create profile will include: chat id, Full name, age, location and a summary of the chat.<br>the profile will be connected to the chat with the chat id. when the support rep presses ‘Finish’ the profile will be stored in the DB. | Functional | Chatting