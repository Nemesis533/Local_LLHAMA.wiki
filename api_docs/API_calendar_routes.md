# API Documentation: `calendar_routes.py`

---

## `POST` /create

**Description:** Create a new calendar event for the current user.

🔒 **Authentication Required:** Yes (login_required)

---

## `POST` /delete/<int:event_id>

**Description:** Delete a calendar event.

🔒 **Authentication Required:** Yes (login_required)

---

## `GET` /events

**Description:** Get upcoming calendar events for the current user (30 day default). Legacy endpoint - use /events/upcoming for more control.

🔒 **Authentication Required:** Yes (login_required)

---

## `GET` /events/<int:event_id>

**Description:** Get specific event by ID.

🔒 **Authentication Required:** Yes (login_required)

**Parameters:**

- event_id Event ID to retrieve

**Returns:** JSON response with event or error

---

## `POST` /events/<int:event_id>/complete

**Description:** Mark event as completed.

🔒 **Authentication Required:** Yes (login_required)

**Parameters:**

- event_id Event ID to mark complete

**Returns:** JSON response with result

---

## `GET` /events/search

**Description:** Search events by term.

🔒 **Authentication Required:** Yes (login_required)

**Returns:** JSON response with matching events

---

## `GET` /events/upcoming

**Description:** Get upcoming events for current user.

🔒 **Authentication Required:** Yes (login_required)

**Returns:** JSON response with events list

---

