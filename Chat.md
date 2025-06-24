# Altzone Chat WebSocket API – Client Integration Guide

## Overview

The Altzone chat system uses WebSockets for real-time messaging. Clients connect to the `/ws/chat` endpoint using JWT authentication. The API supports both global and clan chat, including message sending and reactions.

---

## 1. WebSocket Connection

**Endpoint:**  
```
ws://<SERVER_HOST>:<PORT>/ws/chat
```

**Authentication:**  
- JWT token is **required** (same token as for api calls).
- Pass the token as a query parameter:  
  `ws://<SERVER_HOST>:<PORT>/ws/chat?token=<JWT_TOKEN>`
- Or as an `Authorization` header:  
  `Authorization: Bearer <JWT_TOKEN>`

If authentication fails, the connection will be rejected.

---

## 2. Connection Flow

1. **Connect** to the WebSocket endpoint with a valid JWT.
2. On connection, the server will:
   - Validate the token.
   - Attach user info to the connection.
   - Automatically join the user to their clan and the global chat rooms.

---

## 3. Message Types

### a. Clan Chat

- **Send a message:**  
  Payload:
  ```json
  {
    "event": "clanMessage",
    "data": {
      "content": "Hello clan!",
      "feeling": "happy" //optional
    }
  }
  ```

- **React to a message:**  
  Payload:
  ```json
  {
    "event": "clanMessageReaction",
    "data": {
      "messageId": "<MESSAGE_ID>",
      "emoji": "🔥"
    }
  }
  ```

### b. Global Chat

- **Send a message:**  
  Payload:
  ```json
  {
    "event": "globalMessage",
    "data": {
      "content": "Hello world!",
      "feeling": "excited" //optional
    }
  }
  ```

- **React to a message:**  
  Payload:
  ```json
  {
    "event": "globalMessageReaction",
    "data": {
      "messageId": "<MESSAGE_ID>",
      "emoji": "👍"
    }
  }
  ```

---

## 4. Receiving Messages

- All chat messages and reactions are broadcast to all connected clients in the relevant room (clan or global).
- The server will send messages in a format similar to:
  ```json
  {
    "chat": "clan", // or "global"
    "event": "newReaction",
    "message": {
      "_id": "<MESSAGE_ID>",
      "content": "Wadup globalz",
      "type": "global",
      "reactions": [
        {
          "playerName": "<PLAYER_NAME>",
          "emoji": "🫡"
        }
      ],
      "createdAt": "2025-06-23T13:03:15.778Z"
    }
  }
  ```

---

## 5. Disconnection & Room Management

- On disconnect, the user is removed from all chat rooms.
- If a user leaves a clan, the server should be notified to remove them from the clan chat room.

---

## 6. Error Handling

- If an error occurs (e.g., invalid token, missing fields), the server may send an error message:
  ```json
  {
    "error": [
      {
        "reason": "NOT_FOUND",
        "field": "_id",
        "value": "68595093c721e4551c90e207",
        "message": "Could not find any objects with specified id",
        "additional": null
      }
    ]
  }
  ```

  Or, for simpler errors:

  ```json
  {
    "error": "Error description"
  }
  ```

---

## 7. Example Usage (JavaScript)

```javascript
const ws = new WebSocket('ws://<SERVER_HOST>:<PORT>/ws/chat?token=<JWT_TOKEN>');

ws.onopen = () => {
  ws.send(JSON.stringify({
    event: 'clanMessage',
    data: { content: 'Hello clan!' }
  }));
};

ws.onmessage = (msg) => {
  const data = JSON.parse(msg.data);
  // handle incoming messages
};
```

---

## 8. Notes

- Replace `<SERVER_HOST>`, `<PORT>`, and `<JWT_TOKEN>` with actual values.
- All payloads must be sent as JSON.
- The server expects specific event names as described above.

---