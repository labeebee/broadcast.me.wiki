**Broadcast.me wiki!**

Welcome!

This will be a python library that provides the user with an option to broadcast her updates to all of her social media channels simultaneously. During the development the focus will be on facebook and twitter and could be grown into other platforms as well.

### Layer 0 : Authentication/Create User
    Responsibility : Creates users or authenticates users for the corresponding PC.
    Inputs : Username, password.
    APIs : signin(username, password): Returns True if signin is successfull, else returns False.
           signup(username, password): Adds the username and password to db.json

    
### Layer 1 : Poster layer
    Responsibility :  Posts to the specific social media channels.
    Inputs : Title, Message
    APIs : is_available(title, userid) - Returns True/False.
           channel_login(Title, username, password) - logs into the available channels.
           formatter(Title, message) : Formats the message specifically for the social channels chosen.
           Returns a dictionary with a formatted message and the corresponding id.
           postme (formatted message, title) - posts the message based on the title.

    Note : Find SDKs for facebook, twitter 


### Layer 3 : UI
    Responsibility : Accepts the message and account Titles.
    Inputs : Message (string), Title (list) of the social media channels the user wants to broadcast to.
 
  

