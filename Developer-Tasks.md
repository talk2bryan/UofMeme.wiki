# UofMeme Developer Tasks
#### Main page (View Memes)
- list of post objects each with associated post information
   - image posted
   - number of comments
   - each post has two clickable buttons for voting
   - associated query to gather data
- button for users to upload their own meme
- button to bring user to a 'create post' page
#### Upload a meme
- text field to receive poster's name
- file field for poster to upload meme (image)
- text field to receive description of post.
- post object with data fields
   - id
   - image
   - description / title
   - score
   - time
- button to publish post
   - gather data (create object) and send to db
- make sure if a post is submitted that the main page actually updates properly
#### Make a meme
- list of image objects that users can select to use for their post
   - tell the user which they are choosing somehow
- text field for text to add to image
   - display character limit
- text field for description / title
- button to publish a post
- button to delete partial post and return to main page
#### Create an account
- users must create an account before they can upload or vote on memes
   - users must have myumanitoba.ca email address
- make a Create an Account button
   - main page is blank until user logs in
#### Vote on memes
- create vote buttons on each meme (up vote, down vote)
- ensure button updates db
- ensure score is displayed in real time
#### Comment on memes
- users can comment on memes
   - must be logged in first
- create text field under each post 
   - create submit comment button
- display all comments under each post in they order they are posted
#### Sorting memes
- change sorting order of memes on main page
- have sorting option drop down on main page
   - "Sort by" drop down -- eg ascending score, date posted, etc
- have Sort button that updates page with Sort By info
#### Flagging memes
- have a Flag button under each meme on main page
   - also have Flag button on each meme page
- flag sends an automated email to administrator to remove post for offensive content
- flagged memes are not shown on main page by default
- add Show Flagged Memes button to show all memes
#### Direct Messaging
- users can send messages to other users
- create Send Message button in each users page
- one user clicks on another's Send Message and opens a New Message page
   - page has a text field for message
   - page has send message button to submit
- create Read Messages button in each user's private page
   - goes to a list of all messages user has received
   - each message has the text and a link to the sender's page
#### Search for memes
- let users search for memes
- text field on page header for search info
- Search button beside search text field
- search looks through DB for Posts that contain entered string in either description or title