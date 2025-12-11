# API Documentation: `settings_routes.py`

---

## `GET` /settings

**Description:** Returns the current settings JSON.

🔒 **Authentication Required:** Yes (login_required)

---

## `POST` /settings

**Description:** Saves incoming settings JSON to a file. Preserves TextToSpeech settings that may not be included in the web UI.

🔒 **Authentication Required:** Yes (login_required)

---

## `GET` /settings/available-gpus

**Description:** Detect and return available CUDA GPUs with their names. Uses nvidia-smi to avoid CUDA initialization issues in forked processes.

🔒 **Authentication Required:** Yes (login_required)

---

## `GET` /settings/available-voices

**Description:** Get list of available voice model files in the piper_voices directory.

🔒 **Authentication Required:** Yes (login_required)

---

## `GET` /settings/language-models

**Description:** Get current language-to-TTS-model mappings.

🔒 **Authentication Required:** Yes (login_required)

---

## `POST` /settings/language-models

**Description:** Update language-to-TTS-model mappings. Expects JSON: {"language_models": {"en": "en_US-amy-medium.onnx", ...}}

🔒 **Authentication Required:** Yes (login_required)

---

## `GET` /settings/model

**Description:** Get current model configuration including assistant name and model settings.

🔒 **Authentication Required:** Yes (login_required)

---

## `POST` /settings/model

**Description:** Update model configuration (currently only assistant name is editable). Expects JSON: {"assistant_name": "LLHAMA"}

🔒 **Authentication Required:** Yes (login_required)

---

## `GET` /settings/prompts

**Description:** Get current LLM prompts configuration.

🔒 **Authentication Required:** Yes (login_required)

---

## `POST` /settings/prompts

**Description:** Update LLM prompts configuration. Expects JSON: {"prompts": {"prompt_name": {"value": "...", "description": "..."}, ...}}

🔒 **Authentication Required:** Yes (login_required)

---

## `GET` /settings/system-settings

**Description:** Get current system settings including safety prompt configuration.

🔒 **Authentication Required:** Yes (login_required)

---

## `POST` /settings/system-settings

**Description:** Update system settings. Expects JSON: {"settings": {"safety": {...}, ...}}

🔒 **Authentication Required:** Yes (login_required)

---

## `GET` /settings/web-search

**Description:** Get current web search configuration.

🔒 **Authentication Required:** Yes (login_required)

---

## `POST` /settings/web-search

**Description:** Update web search configuration. Expects JSON: {"config": {"allowed_websites": [...], "max_results": 3, "timeout": 10, "api_tokens": {...}}}

🔒 **Authentication Required:** Yes (login_required)

---

