TCP/IP is used, rather than UDP. The reason is that some large blocks of data is sometimes sent, and TCP/IP helps assemble the messages and sort them in correct order.

All messages follow the same basic protocol:   
LL LH ID M M M M ...   
Where the length of the message is coded into the first two bytes. LL is the low byte of the 16 bit word, and LH the high byte. The length information includes the complete message (that is, the length bytes also).

Every message has an ID that identifies what type of message it is.
The IDs (also called commands) are defined in [Source/client_prot.h](https://github.com/larspensjo/ephenation-client/blob/master/Source/client_prot.h).
Messages can be sent from several places in the client application, but always using the main process and the [SendMsg](https://github.com/larspensjo/ephenation-client/blob/5885c68d65ef30a0db6b6dc13134617e18ba4447/Source/connection.cpp#L199) function.
All received messages are handled by [parse()](https://github.com/larspensjo/ephenation-client/blob/9f01e80144331958b57df1f494dd6a9901da10f4/Source/parse.cpp#L210), also from the main process.

On the server side, a unique goroutine (light weight thread) is created for each connected player.
They have one socket each. All incoming messages for a player is read and parsed by [ManageOneClient2_WLuWLqWLmBlWLcWLw](https://github.com/larspensjo/ephenation-server/blob/bfb41f251a730c10985c7b0bebfc8baca290d7cf/src/cmd/server/listener.go#L242).
The sending of messages from the server is done from many places, but they all pass through [writeBlocking_Bl](https://github.com/larspensjo/ephenation-server/blob/2be9edfa413054365ef09f58fde9862d6b924bd1/src/cmd/server/manage_clients.go#L1066), in the goroutine allocated for the player.
