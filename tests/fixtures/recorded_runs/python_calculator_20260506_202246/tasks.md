# System Execution Plan

## Task 1: core_arithmetic_operations

**Complexity:** low

### User Story

As a developer, I need a reusable arithmetic module that provides addition, subtraction, multiplication, and division functions with proper error handling, so that other parts of the application can perform calculations reliably.

### Acceptance Criteria

- Unit tests covering add, subtract, multiply, and divide functions, including division-by-zero raising a custom ZeroDivisionError with a clear message.
- Implement function `add(a, b)` returning the sum of two numbers.
- Implement function `subtract(a, b)` returning the difference of two numbers.
- Implement function `multiply(a, b)` returning the product of two numbers.
- Implement function `divide(a, b)` returning the quotient; if `b` is zero, raise a `ZeroDivisionError` with message "Cannot divide by zero".
- All functions must accept both integers and floats and return a float when appropriate.
- The module must be named `operations.py` and reside in a `calculator/` package.


## Task 2: input_validation_utilities

**Complexity:** low

### User Story

As a developer, I need utilities to safely read numeric input from the console, so that the application can robustly handle invalid user entries.

### Acceptance Criteria

- Unit tests for `parse_number(input_str)` that verify valid integer, valid float, and invalid strings returning a `ValueError` with message "Please enter valid numbers".
- Implement function `parse_number(input_str: str) -> float` that attempts to convert the string to a float and raises `ValueError` with the specified message on failure.
- Implement function `prompt_number(prompt: str) -> float` that repeatedly calls `input(prompt)` until `parse_number` succeeds, then returns the float.
- The utilities must be placed in `input_utils.py` inside the `calculator/` package.


## Task 3: command_line_interface

**Complexity:** medium

### User Story

As a user, I want a simple menu-driven CLI that lets me choose an operation, enter two numbers, see the result, and exit, so that I can perform a single calculation quickly.

### Dependencies

- core_arithmetic_operations
- input_validation_utilities

### Acceptance Criteria

- Unit tests for `run_cli()` using `unittest.mock` to simulate user input for each operation (addition, subtraction, multiplication, division) and verify the correct result is printed, as well as a test that simulates division by zero and checks the error message "Error: Cannot divide by zero" is printed.
- Display a menu with options 1-4 for the four operations.
- Read the user's operation choice, validate it (must be 1‑4), and re-prompt on invalid choice.
- Prompt for the two numbers using the utilities from `input_utils`.
- Perform the selected operation by calling the appropriate function from `operations`.
- Print the result in the format "Result: <value>" or print the custom error message for division by zero.
- After displaying the result or error, the CLI exits.
- The CLI code must be placed in `cli.py` inside the `calculator/` package.


## Task 4: application_entry_point

**Complexity:** low

### User Story

As an end‑user, I need a single executable script that launches the calculator CLI, so that I can run the program from the command line.

### Dependencies

- command_line_interface

### Acceptance Criteria

- Unit test that imports `run_cli` from `calculator.cli` and calls it with mocked input to ensure the script can be executed without raising unexpected exceptions.
- Create a top‑level `main.py` that imports `run_cli` and invokes it under `if __name__ == "__main__":` guard.
- The script must be executable via `python main.py` and result in the described CLI behavior.

