# Chapter 7: Real-time Functionality with Socket.io

The core of the real-time chat experience is powered by Socket.io, a library that enables low-latency, bidirectional communication between the client and the server. This chapter details how Socket.io is implemented for real-time messaging and tracking user online status.

## Socket.io Server (`socket/socket.js`)

The Socket.io server is initialized and attached to the main HTTP server. It maintains a map (`userSocketMap`) to associate a `userId` with their unique `socket.id`. This mapping is crucial for sending events to specific users.

`const userSocketMap = {}; // {userId: socketId}`

## User Presence (Online Status)

The application provides a real-time view of which users are currently online.

1.  **Connection:** When a client connects, the server listens for the `connection` event. It retrieves the `userId` from the socket's handshake query and stores the `userId` and `socket.id` pair in the `userSocketMap`.
2.  **Broadcasting Online Users:** Immediately after a new user connects or disconnects, the server emits a `getOnlineUsers` event to *all* connected clients. This event sends an updated list of the keys from `userSocketMap` (which are the `userId`s of all online users).
    `io.emit("getOnlineUsers", Object.keys(userSocketMap));`
3.  **Disconnection:** When a client disconnects, the server listens for the `disconnect` event, removes the user's entry from `userSocketMap`, and broadcasts the updated list of online users again.

## Real-time Messaging

When a user sends a message, it is delivered to the recipient in real-time if they are online.

1.  **Sending a Message:** The client sends a `POST` request to the `/api/messages/send/:id` endpoint.
2.  **Server-side Logic (`message.controller.js`):**
    -   The `sendMessage` controller saves the new message to the database.
    -   It then calls `getReceiverSocketId(receiverId)` to look up the recipient's `socket.id` from the `userSocketMap`.
3.  **Emitting the Event:** If a `socket.id` is found (meaning the user is online), the server emits a `newMessage` event directly to that specific user's socket.
    `io.to(receiverSocketId).emit("newMessage", newMessage);`
4.  **Client-side Listening:** The recipient's client is always listening for the `newMessage` event. When it receives the event, it appends the new message to the current conversation, updating the UI instantly without a page refresh.

### Message Flow Sequence Diagram

This diagram illustrates the process of sending a real-time message.

```mermaid
sequenceDiagram
    participant ClientA as User A's Browser
    participant Server
    participant ClientB as User B's Browser

    ClientA->>Server: POST /api/messages/send/userB_id (Send Message)
    Server->>Server: Save message to Database
    Server->>Server: Get User B's socketId from userSocketMap
    alt User B is Online
        Server->>ClientB: emit('newMessage', messageData)
        ClientB->>ClientB: Update UI with new message
    end
    Server-->>ClientA: 201 Created (Message Sent)
```