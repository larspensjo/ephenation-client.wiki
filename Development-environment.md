The 64-bit server binaries are available in the download link, https://github.com/larspensjo/ephenation-server/downloads. There are a couple of advantages of having a server of your own:

1. You can test things (construction, etc) with no worry about making problems for players.
1. You can debug the client (single-stepping, etc) without having to worry about other players trying to interact with you.
1. It is possible to run the client with automatic log-in (option --testuser). That is how I usually start it from debugger or the IDE (CodeBlocks).

The --testuser can be enabled for specific IP addresses in the server configuration.
