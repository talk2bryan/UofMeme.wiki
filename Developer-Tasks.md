TODO: refine tasks and create trello cards from these
# UofMeme Developer Tasks
#### Main page
- list of post objects each with associated post information
   - image posted
   - number of comments
   - each post has two clickable buttons for voting
   - associated query to gather data
- button for users to upload their own meme
- button to bring user to a 'create post' page
#### Upload meme page
- text field to receive poster's name
- file field for poster to upload meme (image)
- text field to receive description of post.
#### New post page
- list of image objects that users can select to use for their post
   - tell the user which they are choosing somehow
- text field for text to add to image
   - character limit
   - parsing for inappropriate subject matter
- text field for description / title
   - character limit
   - parsing for inappropriate subject matter
- button to publish a post
   - gotta send that data somewhere
- button to trash post
   - delete partial post and return to main page
#### New post itself
- post object with data fields
   - id
   - image
   - description / title
   - score
   - time
### Publish post
- button to publish post
   - gather data (create object?) and send to db
- make sure if a post is submitted that the main page actually updates properly
