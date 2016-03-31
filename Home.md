Welcome to the server wiki!

Team:

Jimmy

Tai

Sapan

Jose

## TODO:
FlareClient.java
-Hide parsing logic inside WebSocket.java

-WebSocket.java method sendBinary must add WebSocket header to binary file and send

-WebSocket.java should have a way to process incoming data, and auto respond to pings, or return data

-Make Network Receive to process incoming open video request
-- Open a VideoParser which checks if file exists (need to add test video)
-- If exists, extract metadata and send back

-Parse 1 frame at a time and send back
--Once we get this working we can figure out how many frames to send at a time  