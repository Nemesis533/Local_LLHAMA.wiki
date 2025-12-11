# API Documentation: `preset_routes.py`

Preset Routes

Web API endpoints for managing configuration presets.
Uses message queue pattern to communicate with main process.

---

## `GET` /presets

**Description:** Get list of all available configuration presets.

🔒 **Authentication Required:** Yes (login_required)

---

## `POST` /presets

**Description:** Create a new preset from provided configuration.

🔒 **Authentication Required:** Yes (login_required)

---

## `GET` /presets/<preset_id>

**Description:** Get detailed information about a specific preset.

🔒 **Authentication Required:** Yes (login_required)

---

## `POST` /presets/<preset_id>/apply

**Description:** Apply a preset to the current configuration. Note: Requires system restart for changes to take effect.

🔒 **Authentication Required:** Yes (login_required)

---

## `GET` /presets/<preset_id>/validate

**Description:** Validate a preset's structure and configuration.

🔒 **Authentication Required:** Yes (login_required)

---

## `GET` /presets/current

**Description:** Get the current configuration summary.

🔒 **Authentication Required:** Yes (login_required)

---

