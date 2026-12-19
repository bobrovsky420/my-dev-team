# System Execution Plan

## Task 1: Implement arithmetic operations module with unit tests

**Complexity:** low

### User Story

As a developer, I need a reusable operations module that provides addition, subtraction, multiplication, and division functions so that the calculator can perform core calculations.

### Acceptance Criteria

- Write unit tests for each operation function covering typical cases, negative numbers, and zero values.
- Create a file `operations.py` defining functions: `add(a, b)`, `sub(a, b)`, `mul(a, b)`, `div(a, b)`.
- Each function returns the correct result for valid numeric inputs.
- The `div` function raises a `ZeroDivisionError` when the divisor is zero.
- All unit tests pass (`pytest` execution returns 0 failures).


## Task 2: Create input validation module with unit tests

**Complexity:** low

### User Story

As a user, I want the calculator to accept only valid numeric inputs so that erroneous data does not cause crashes.

### Acceptance Criteria

- Write unit tests for the validation helpers covering valid numbers, non‑numeric strings, and edge cases like empty input.
- Create a file `input_validation.py` exposing functions: `parse_number(raw_input: str) -> float` and `is_valid_menu_choice(choice: str) -> bool`.
- `parse_number` returns a float for valid numeric strings and raises a `ValueError` for invalid input.
- `is_valid_menu_choice` returns True only for menu options '1'‑'5'.
- All unit tests pass.


## Task 3: Build interactive menu system with integration tests

**Complexity:** medium

### User Story

As a user, I need a clear text menu to select an operation, enter numbers, and see results, so I can use the calculator easily.

### Dependencies

- Implement arithmetic operations module with unit tests
- Create input validation module with unit tests

### Acceptance Criteria

- Write integration tests that simulate a full user flow (menu display, selection, number entry, result output) using `unittest.mock` to patch `input` and `print`.
- Create a file `menu.py` containing a function `run_menu()` that:
-   - Displays the numbered menu (Add, Subtract, Multiply, Divide, Exit).
-   - Validates the user's menu choice using `input_validation.is_valid_menu_choice`.
-   - Prompts for two numbers, validates them with `input_validation.parse_number`.
-   - Calls the appropriate operation from `operations`.
-   - Handles `ZeroDivisionError` by printing "Error: Division by zero not allowed" and returns.
-   - Prints the result formatted to two decimal places.
-   - Returns after completing one operation (or after handling an error).
- All integration tests pass, confirming correct menu flow, error handling, and output formatting.


## Task 4: Create main entry point script with end‑to‑end test

**Complexity:** medium

### User Story

As a user, I want to run the calculator from the command line and have it execute a single operation then exit, so the program behaves as specified.

### Dependencies

- Build interactive menu system with integration tests

### Acceptance Criteria

- Write an end‑to‑end test that runs the script via `subprocess` and verifies that it exits after one operation.
- Create a file `main.py` that imports `menu.run_menu` and invokes it inside a `if __name__ == "__main__":` guard.
- The script displays the menu, processes a single valid operation, prints the correctly formatted result, and then terminates.
- Running `python main.py` in a terminal follows the described behavior.
- The end‑to‑end test passes.

