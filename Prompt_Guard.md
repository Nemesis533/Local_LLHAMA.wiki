# Documentation for `Prompt_Guard.py`

## Function `__init__`

**Parameters:**

- `model_path`: Path to the directory containing the guard model.
- `prompt_guard_model_name`: Name of the prompt guard model.
- `device`: Device to run the model on (e.g., 'cuda' or 'cpu').
- `threshold`: Probability threshold to classify prompt as safe.

## Function `load_model`

**Description:**

Load the LLaMA-based prompt guard model with FP16 precision.


## Function `build_prompt`

**Description:**

Build a short-form prompt formatted for the safety classifier.

**Parameters:**

- `user_input`: Raw user input string.

## Function `is_safe`

**Description:**

Check if the user input is safe or suspicious.

**Parameters:**

- `user_input`: Raw user input string to evaluate.

