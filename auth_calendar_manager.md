# Documentation for `calendar_manager.py`

## Function `__init__`

**Parameters:**

- `db_path:`: Path to SQLite database file. If None, uses default location.

## Function `_get_connection`


## Function `_init_database`


## Function `add_reminder`

**Parameters:**

- `title:`: Title of the reminder
- `due_datetime:`: When the reminder is due (ISO format or natural language)
- `description:`: Optional description
- `repeat_pattern:`: 'none', 'daily', 'weekly', 'monthly', 'yearly'
- `notification_minutes:`: Minutes before to notify (0 = at time)
- `user_id:`: User ID for per-user calendars (None for voice-created generic entries)

## Function `add_appointment`

**Parameters:**

- `title:`: Title of the appointment
- `due_datetime:`: When the appointment is scheduled
- `description:`: Optional description
- `notification_minutes:`: Minutes before to notify (default 15)
- `user_id:`: User ID for per-user calendars (None for voice-created generic entries)

## Function `add_alarm`

**Parameters:**

- `title:`: Title/label for the alarm
- `due_datetime:`: When the alarm should go off
- `repeat_pattern:`: 'none', 'daily', 'weekly'
- `user_id:`: User ID for per-user calendars (None for voice-created generic entries)

## Function `_add_event`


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

