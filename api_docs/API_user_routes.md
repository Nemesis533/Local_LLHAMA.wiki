# API Documentation: `user_routes.py`

---

## `GET` /api/current_user

**Description:** Returns information about the currently authenticated user.

🔒 **Authentication Required:** Yes (login_required)

---

## `POST` /from_user_text

**Description:** Receives user text from the frontend and processes it. Uses dedicated chat handler to avoid state machine conflicts. Returns the conversation_id so frontend can store and send it with next message.

🔒 **Authentication Required:** Yes (login_required)

---

## `POST` /new_conversation

**Description:** Create a new conversation immediately and return its ID. Frontend should call this when "new chat" button is clicked, then use the returned conversation_id for subsequent messages.

🔒 **Authentication Required:** Yes (login_required)

---

