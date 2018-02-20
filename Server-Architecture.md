The server comprises of 
* a Web server **(Nginx)**
* and an App server **(Puma)**

**When the browser makes a request:**
### Nginx

Nginx receives the request and uses _**routes**_ as contained in `config/routes.rb` to find out which controller to use to serve the said request. Nginx acts as a load balancer and routes the external requests to a pool of **puma** processes which then runs it on one of its threads. This project currently uses version nginx/1.10.3

### Puma
Puma is a multi-threaded app server written in Ruby. This project uses version 3.11.

The server also combines the raw data received from the Controller into a fitting HTTP response before sending it back to the user.

Here is a diagram of the interaction between Nginx and Puma
![Our server configuration](https://github.com/talk2bryan/UofMeme/blob/master/documentation_resources/images/UofMeme_Server_Concept.png)

Here is also a high-level diagram of how the application interacts with both mobiles and PC's
![High Level representation of our application](https://github.com/talk2bryan/UofMeme/blob/master/documentation_resources/images/UofMeme_HighLevel_Arch.jpeg)