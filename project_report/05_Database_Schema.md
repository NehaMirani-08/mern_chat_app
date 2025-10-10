# Chapter 5: Database Schema

The application's data is stored in a MongoDB database. The structure of the data is defined using Mongoose schemas, which ensure consistency and provide validation. There are three core models in this application: `User`, `Conversation`, and `Message`.

## Entity-Relationship (ER) Diagram

The following diagram illustrates the relationships between the main entities in the database.

```mermaid
erDiagram
    USER {
        ObjectId _id PK
        string fullName
        string username
        string password
        string gender
        string profilePic
    }
    CONVERSATION {
        ObjectId _id PK
        array participants FK
        array messages FK
    }
    MESSAGE {
        ObjectId _id PK
        ObjectId senderId FK
        ObjectId receiverId FK
        string message
    }

    USER ||--|{ CONVERSATION : "participates in"
    USER ||--|{ MESSAGE : "sends/receives"
    CONVERSATION ||--|{ MESSAGE : "contains"
```

## Models

### 1. User Model (`user.model.js`)

The `User` model represents the users of the application.

-   **`fullName`**: `String` - The full name of the user. (Required)
-   **`username`**: `String` - The unique username for login. (Required, Unique)
-   **`password`**: `String` - The hashed password of the user. (Required, Min length: 6)
-   **`gender`**: `String` - The gender of the user. (Required, Enum: `["male", "female"]`)
-   **`profilePic`**: `String` - URL to the user's profile picture. (Default: empty string)
-   **`timestamps`**: Automatically adds `createdAt` and `updatedAt` fields.

### 2. Conversation Model (`conversation.model.js`)

The `Conversation` model represents a conversation between two or more users.

-   **`participants`**: `[ObjectId]` - An array of `User` ObjectIds who are part of the conversation. (Ref: `User`)
-   **`messages`**: `[ObjectId]` - An array of `Message` ObjectIds that belong to this conversation. (Ref: `Message`, Default: empty array)
-   **`timestamps`**: Automatically adds `createdAt` and `updatedAt` fields.

### 3. Message Model (`message.model.js`)

The `Message` model represents a single message sent from one user to another.

-   **`senderId`**: `ObjectId` - The ID of the user who sent the message. (Required, Ref: `User`)
-   **`receiverId`**: `ObjectId` - The ID of the user who received the message. (Required, Ref: `User`)
-   **`message`**: `String` - The content of the message. (Required)
-   **`timestamps`**: Automatically adds `createdAt` and `updatedAt` fields, indicating when the message was sent.