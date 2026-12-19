# System Execution Plan

## Task 1: Define custom exceptions for calculator errors

**Complexity:** low

### User Story

As a developer, I need a clear error handling mechanism so that the calculator can gracefully handle division by zero and invalid inputs.

### Acceptance Criteria

- Unit tests verify that the custom exceptions `DivisionByZeroError` and `InvalidNumberError` are defined and inherit from `Exception`.
- The module `error_handling.py` defines `DivisionByZeroError` with an appropriate error message.
- The module `error_handling.py` defines `InvalidNumberError` with an appropriate error message.
- No other functionality is implemented in this file.


## Task 2: Implement input validation functions

**Complexity:** low

### User Story

As a user, I want the calculator to accept only valid numeric inputs, so that erroneous data is caught early.

### Acceptance Criteria

- Unit tests cover `parse_number(input_str)` returning a float for valid numeric strings and raising `InvalidNumberError` for invalid strings.
- The module `input_validation.py` provides a function `parse_number(input_str: str) -> float` that uses try/except to convert the string.
- The function raises `InvalidNumberError` (from `error_handling.py`) when conversion fails.
- No I/O or printing occurs in this module.


## Task 3: Implement operation execution functions

**Complexity:** medium

### User Story

As a user, I need the calculator to correctly perform the selected arithmetic operation.

### Dependencies

- Define custom exceptions for calculator errors
- Implement input validation functions

### Acceptance Criteria

- Unit tests verify that `execute_operation(op: str, a: float, b: float)` returns correct results for '+', '-', '*', '/' and raises `DivisionByZeroError` when `op` is '/' and `b` is zero.
- The module `operation_execution.py` defines `execute_operation` handling the four operations.
- Division by zero triggers the custom `DivisionByZeroError` from `error_handling.py`.
- Invalid operation symbols raise a generic `ValueError` with a clear message.


## Task 4: Implement result display function

**Complexity:** low

### User Story

As a user, I want to see the calculation result clearly printed to the console.

### Acceptance Criteria

- Unit tests confirm that `display_result(value: float)` prints the string `Result: {value}` to stdout.
- The module `result_display.py` contains only the `display_result` function and no other logic.


## Task 5: Build CLI entry point and integration tests

**Complexity:** medium

### User Story

As a user, I want a simple command‑line interface that prompts for two numbers and an operation, performs the calculation, shows the result, and exits.

### Dependencies

- Define custom exceptions for calculator errors
- Implement input validation functions
- Implement operation execution functions
- Implement result display function

### Acceptance Criteria

- Integration tests simulate user input for a valid operation (e.g., `2`, `3`, `+`) and assert that the program prints `Result: 5.0` and exits.
- Integration tests simulate division by zero input and assert that the program prints `Error: Division by zero` and exits.
- Integration tests simulate invalid numeric input and assert that the program prints `Error: Invalid number format` and exits.
- The script `main.py` orchestrates prompting, validation, execution, and display using the previously defined modules.
- All error messages match the specification exactly.

