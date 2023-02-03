Welcome to the goRoomChat wiki!

Server Functions

1. handleConnection
Manages incoming connections from clients, ensuring that each connection is properly established and maintained.

2. joinRoom
Allows clients to either create a new chat room or join an existing one. Clients are able to participate in the chat room once they have joined.

3. broadcast
Sends messages from one client to all other clients in the chat room. This function enables all participants in the room to receive and share messages.

4. encrypt
Encrypts messages before they are sent, using a secure encryption algorithm to protect the confidentiality of the message.

5. decrypt
Decrypts messages that have been encrypted, allowing the recipient to read the original message.

6. getHash
Generates public and private keys for each client, which are used to secure communication and ensure that messages cannot be intercepted or tampered with. This function helps to maintain the privacy and security of communication within the chat room.

Client Functions

1. handleConnection
Establishes and manages the connection between the client and the server, ensuring that communication is secure and reliable.

2. getUser
Gets the user's name or identifier, which is used to identify the user in the chat room.

3. option
Allows the user to select between creating a new chat room or joining an existing one.

4. nombreSala
Provides the name of the chat room that the user has joined or created.

5. mensajes
Displays all messages that have been sent and received within the chat room.

6. getHash
Generates public and private keys for the user, which are used to secure communication and ensure that messages cannot be intercepted or tampered with.

7. encrypt
Encrypts messages before they are sent, using a secure encryption algorithm to protect the confidentiality of the message.

8. decrypt
Decrypts messages that have been encrypted, allowing the user to read the original message.
