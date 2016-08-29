**Broadcastme wiki!**

Welcome!

This will be a python library that provides the user with an option to broadcast her updates to all of her social media channels simultaneously. During the development the focus will be on facebook and twitter and could be grown into other platforms as well.

### Layer 0 : 
    Responsibility : Handle Messages and accounts. 
    Inputs : Message (string), ids (dictionary) of the social media channels the user wants to broadcast to.
    APIs : is_active(account_keys, saved_id_dict) returns the keys common to both dictionaries.
           formatter(message, is_active()) : Formats the message specifically for the social channels chosen.
           Returns a dictionary with a formatted message and the corresponding id.           

### Layer 1 :
    Responsibility :  Posts to the specific social media channels.
    Inputs : The dictionary returned from formatter ()

    Note : A thorough study of social media APIs available needed.

