Welcome to the Web-BFT wiki!

TODOs:
- ~Implement ClientSide ServiceProxy and TOM Sender~
- ~Implement ClientSide CommunicationSystem and Websocket Service~
- ~Implement Serverside WebsocketHandler~
- ~Adjust Serverside to accept and establish websocket connections~
- ~Implement serverside receive() method for web clients (websocket handler)~
- ~Implement Serverside send() method for web clients (websocket handler)~
- ~Implement Serverside JSON Parsing in Websocket Handler~
- ~Implement Clientside InvokeUnordered() method~
- ~Implement InvokeUnordered() method~
- ~Implement Demo for Testing (Counter App)~
- ~Test if reply is delivered back to the client correctly~
- ~Implement InvokeOrdered() etc on the client side~
- ~Adjust serverside to handle web clients and java clients at the same time~
- ~Implement Validation logic (bft quorum) on the client side~ 
- ~Implement Reconfiguration and view management client side~
- ~Implement Client Authentication with MACs~
- Use DNS query for replica discovery
- Refactoring of WebsocketHandler, create own class for JSON Formating Stuff
- Implement HTTP Alternative to Websockets for the Communication System

Bugs:
- Client Reconfig does not always work
- ~Fix Message parsing of the byte[] content property~
