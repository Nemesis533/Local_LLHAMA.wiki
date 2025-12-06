# Documentation for `Simple_Functions.py`

## Function `__init__`

**Description:**

Initialize with home location.

**Parameters:**

- `home_location`: Dictionary with 'latitude' and 'longitude'.
- `command_schema_path`: Optional path to command schema file.
- `allow_internet_searches`: Whether to allow internet-based searches (Wikipedia, news, etc.)

## Function `_load_command_schema`

**Description:**

Load command schema from a JSON file.

**Parameters:**

- `filepath`: Path to the command schema file.

## Function `call_function_by_name`

**Description:**

Call a method by name if it exists and is callable.

**Parameters:**

- `function_name`: Name of the method to call.

## Function `get_wikipedia_summary`

**Description:**

Fetch a short introductory summary from Wikipedia for a given topic.

**Parameters:**

- `topic`: Topic/article name as a string.

## Function `get_news_summary`

**Description:**

Fetch a summary of the latest global news related to a query.

**Parameters:**

- `query`: Search term string.

## Function `_format_weather_response`

**Description:**

Format a consistent weather response message.

**Parameters:**

- `location`: Location name or description.
- `temperature`: Temperature value.
- `condition`: Optional weather condition description.
- `wind_speed`: Optional wind speed value.

## Function `home_weather`

**Description:**

Fetch weather forecast from a local weather server.

**Parameters:**

- `place`: Optional location parameter (currently unused).

## Function `add_reminder`

**Parameters:**

- `title:`: What to be reminded about
- `when:`: When to be reminded (e.g., "2025-12-25 09:00", "tomorrow at 15:00")
- `description:`: Optional additional details
- `repeat:`: Repeat pattern - "none", "daily", "weekly", "monthly", "yearly"

## Function `add_appointment`

**Parameters:**

- `title:`: Appointment title/purpose
- `when:`: When the appointment is scheduled (e.g., "2025-12-25 14:00")
- `description:`: Optional appointment details

## Function `add_alarm`

**Parameters:**

- `title:`: Alarm label/purpose
- `when:`: When the alarm should go off (e.g., "2025-12-25 07:00", "tomorrow at 6:30")
- `repeat:`: Repeat pattern - "none", "daily", "weekly"

## Function `get_upcoming_reminders`

**Parameters:**

- `days:`: Number of days to look ahead (default 7)

## Function `get_upcoming_appointments`

**Parameters:**

- `days:`: Number of days to look ahead (default 7)

## Function `get_alarms`


## Function `complete_reminder`

**Parameters:**

- `search_term:`: Text to search for in reminder titles

## Function `delete_reminder`

**Parameters:**

- `search_term:`: Text to search for in event titles

## Function `get_all_upcoming_events`

**Parameters:**

- `days:`: Number of days to look ahead (default 7)

## Function `list_calendar`

**Parameters:**

- `days:`: Number of days to look ahead (default 7)

## Function `get_coordinates`

**Description:**

Get latitude and longitude coordinates for a given place name.

**Parameters:**

- `place_name`: Name of the place to geocode.

## Function `get_weather`

**Description:**

Fetch current weather for a specified place.

**Parameters:**

- `place`: Place name string.

## Function `find_matching_action`

**Description:**

Find a matching simple function action for the given command.

**Parameters:**

- `command_json`: Single command dict or list of commands.

## Function `_replace_target_with_entity_id`

**Description:**

Recursively replace 'target' keys with 'entity_id' in command JSON.

**Parameters:**

- `command`: Dict or list representing the command(s).

