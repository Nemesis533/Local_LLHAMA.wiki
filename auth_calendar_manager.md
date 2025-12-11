# Documentation for `calendar_manager.py`

## Function `__init__`

**Parameters:**

- `pg_client:`: PostgreSQL_Client instance. If None, creates new one.

## Function `add_event`

**Parameters:**

- `event_type:`: Type of event - 'reminder', 'appointment', or 'alarm'
- `title:`: Title of the event
- `due_datetime:`: When the event is due (ISO format or natural language)
- `description:`: Optional description
- `repeat_pattern:`: 'none', 'daily', 'weekly', 'monthly', 'yearly'
- `notification_minutes:`: Minutes before to notify (None = use defaults)
- `user_id:`: User ID for per-user calendars (None for voice-created generic entries)

## Function `_add_event`

**Description:**

Internal method to add any type of event.

**Parameters:**

- `event_type`: Type of event (reminder, alarm, etc.)
- `title`: Event title/label
- `due_datetime`: Event datetime string
- `description`: Event description
- `repeat_pattern`: Repeat pattern ('none', 'daily', 'weekly')
- `notification_minutes`: Minutes before to notify
- `user_id`: User ID for per-user events

## Function `_parse_datetime`

**Parameters:**

- `datetime_str:`: Input datetime string

## Function `get_upcoming_events`

**Parameters:**

- `event_type:`: Filter by type ('reminder', 'appointment', 'alarm') or None for all
- `days:`: Number of days to look ahead
- `include_completed:`: Include completed events
- `user_id:`: Filter by user ID (None = all events including generic voice-created ones)

## Function `get_event_by_id`

**Description:**

Get a specific event by ID.

**Parameters:**

- `event_id`: Event ID to retrieve

## Function `search_events`

**Parameters:**

- `search_term:`: Text to search for
- `event_type:`: Optional filter by event type

## Function `complete_event`

**Parameters:**

- `event_id:`: ID of the event to complete

## Function `update_event`

**Parameters:**

- `event_id:`: ID of the event to update
- `kwargs:`: Properties to update (title, description, due_datetime, etc.)

## Function `delete_event`

**Parameters:**

- `event_id:`: ID of the event to delete

## Function `delete_completed_events`

**Parameters:**

- `days_old:`: Delete events completed more than this many days ago

## Function `parse_time_portion`

**Parameters:**

- `time_str:`: Time string to parse
- `smart_am_pm:`: If True and no AM/PM specified, intelligently choose based on reference_time
- `reference_time:`: Datetime to compare against for smart AM/PM detection

