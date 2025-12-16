# Documentation for `simple_functions.py`

## Function `__init__`

**Description:**

Initialize with home location.

**Parameters:**

- `home_location`: Dictionary with 'latitude' and 'longitude'.
- `command_schema_path`: Optional path to command schema file.
- `allow_internet_searches`: Whether to allow internet-based searches (Wikipedia, news, etc.)
- `pg_client`: PostgreSQL_Client instance for calendar operations.
- `ollama_host`: Ollama server host URL (e.g., "192.168.1.1:11434")
- `ollama_embedding_model`: Ollama embedding model name (e.g., "embeddinggemma")
- `settings_loader`: SettingLoaderClass instance for loading web search config

## Function `_load_web_search_config`

**Description:**

Load web search configuration from JSON file.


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
- `user_id`: Optional user ID for memory search fallback.

## Function `get_news_summary`

**Parameters:**

- `query`: Search term string (topic, person, location, etc.)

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

Fetch weather forecast for home location using Open-Meteo API.

**Parameters:**

- `place`: Optional location parameter (currently unused).

## Function `add_event`

**Parameters:**

- `event_type:`: Type of event - "reminder", "appointment", or "alarm"
- `title:`: Event title or what to remember
- `when:`: When the event occurs (e.g., "2025-12-25 09:00", "tomorrow at 15:00")
- `description:`: Optional additional details
- `repeat:`: Repeat pattern - "none", "daily", "weekly", "monthly", "yearly"
- `user_id:`: Optional user ID for web chat users

## Function `get_events`

**Parameters:**

- `days:`: Number of days to look ahead (default 7)
- `event_type:`: Optional filter - "reminder", "appointment", "alarm", or None for all

## Function `manage_event`

**Parameters:**

- `operation:`: Action to perform - "complete" or "delete"
- `search_term:`: Text to search for in event titles/descriptions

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

## Function `get_display_name`

**Description:**

Get the display name for a simple function action.

**Parameters:**

- `action_name`: The action name to look up

## Function `find_in_memory`

**Parameters:**

- `query:`: Text query to search for in past conversations
- `user_id:`: User ID to filter messages by
- `limit:`: Number of similar messages to return (default 3)

## Function `_replace_target_with_entity_id`

**Description:**

Recursively replace 'target' keys with 'entity_id' in command JSON.

**Parameters:**

- `command`: Dict or list representing the command(s).

