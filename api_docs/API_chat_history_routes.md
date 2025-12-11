# API Documentation: `chat_history_routes.py`

Chat History routes

Handles loading and displaying conversation history for the web UI.
Provides endpoints for listing conversations and retrieving full conversation details.

---

## `GET` /conversations

**Description:** Get list of all conversations for current user.

🔒 **Authentication Required:** Yes (login_required)

**Returns:** JSON response with conversation list or error

---

## `GET` /conversations/<conversation_id>

**Description:** Get full conversation with all messages.

🔒 **Authentication Required:** Yes (login_required)

**Parameters:**

- conversation_id ID of conversation to retrieve

**Returns:** JSON response with full conversation or error

---

## `POST` /conversations/<conversation_id>/delete

**Description:** Delete a conversation (only if it belongs to current user).

🔒 **Authentication Required:** Yes (login_required)

**Parameters:**

- conversation_id ID of conversation to delete

**Returns:** JSON response with deletion result or error

---

