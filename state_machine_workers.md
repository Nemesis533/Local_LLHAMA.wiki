# Documentation for `workers.py`

## Function `__init__`

**Parameters:**

- `state_machine_instance`: Reference to the parent StateMachineInstance

## Function `sound_player_worker`


## Function `command_worker`


## Function `calendar_checker_worker`


## Function `_send_calendar_notification`

**Parameters:**

- `event`: Event dictionary
- `event_type`: Type of event (reminder/alarm)
- `due_time`: Event due time

## Function `_send_reminder_to_web`

**Parameters:**

- `event`: Event dictionary
- `event_type`: Type of event

## Function `_cleanup_triggered_events`

**Parameters:**

- `triggered_events`: Set of triggered event IDs
- `calendar_manager`: Calendar manager instance
- `now`: Current datetime

