# new
PeerCraft:new(name:String/Int<optional>):Table<PeerCraft Instance>

# on
p2p:on(event:String,func:Function(payload:Any,peer:Table)):Void
## payload
A payload could be anything passed along including a function as text which can be ran
## peer
The peer is a table containing the peer information of the peer that send the event payload
- peer.username (The username or computer label)
- peer.id (The peer id of the peer who sent the label)

# send
p2p:send(event:String,payload:Any):Void
Sends an event with a payload as the second parameter

# getRooms
p2p.getRooms(lobby:String):Table<{room:String,users:Int,public:Boolean}>
Accepts a lobby name and returns an array of Rooms 
- room is the String name of the room
- users is the Integer of users in the room
- public is a Boolean describing whether it requires a password

# connect
p2p:connect(lobby:String, room:String, password:String<optional>):Void
Connect will add you to the current room But does not initiate any functionality you must finally attach your event loop

# attachEventLoop
p2p:attachEventLoop(eventloop:Function):Void
attachEventLoop must be called last and will be ran in parallel with the WebSocket receive events as well as pinging the lobby room api to keep you active in the room list

# Notes
Most of these require the function to be called with the instance passed in so using : is necessary or pass your p2p instance as your first parameter