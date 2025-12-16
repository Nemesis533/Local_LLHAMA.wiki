# Documentation for `audio_input.py`

## Function `init_model`

**Description:**

Loads the Whisper model onto the specified device.

**Parameters:**

- `device:`: The device to load the model on ('cpu', 'cuda', etc.). If None, reads from system_settings.json or auto-detects.

## Function `transcribe_audio`

**Description:**

Transcribes the audio from the given file using Whisper.

**Parameters:**

- `filename:`: Path to the audio file to transcribe.

## Function `pause`

**Description:**

Pause wake word detection to free audio device.


## Function `resume`

**Description:**

Resume wake word detection.


