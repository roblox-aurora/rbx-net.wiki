Functions are useful for messages you want to send that expect a response. This could be grabbing information from the server, such as getting a player's inventory, getting a list of items a player can purchase and so forth.

# Overview
rbx-net has two main function classes:

* **ServerFunction** (`NetServerFunction`)
  - This class handles functions from the server.
* **ClientFunction** (`NetClientFunction`)
  - This class handles functions from the client. (the player)