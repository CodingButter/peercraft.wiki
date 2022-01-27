## Require
```lua
local PeerCraft = require "peercraft"
```
Peercraft is instance based so you can create multiple instances as long as each instance has a different name passed in to the constructor. Not sure how that can be utilized but its there 

## Initialization
### Basic Initialization 
If no name is provided peercraft will initialize with the label of your computer
```lua
local p2p = PeerCraft:new()
```
### Initialize with Custom Name
If you'd like to set the name that you'll be using to connect to a room with that can be done like so
```lua
local p2p = PeerCraft:new("Evil CodingButter")
```

### Returns 
PeerCraft:new() returns a table with some handy methods and attributes

- [on](!https://github.com/CodingButter/peercraft/wiki/Methods#on)
- send
- connect
- attachEventLoop
- getRooms
- joinRoom
