# System Execution Plan

## Task 1: Implement Simple Calculator Console Application with TDD

**Complexity:** low

### User Story

As a user, I want to perform a basic arithmetic operation via the command line, so I can quickly compute results.

### Acceptance Criteria

- Write unit tests covering input parsing, operation selection, calculation logic, division-by-zero handling, and output formatting using Python's unittest framework.
- The script prompts the user to choose an operation (+, -, *, /) and then to enter two numbers.
- If a user enters a non-numeric value, the script re-prompts with the message "\033[91mPlease enter a valid number\033[0m" displayed in red.
- If the user selects division and the second number is zero, the script displays "\033[91mError: Cannot divide by zero\033[0m" in red and exits gracefully.
- For valid inputs, the script computes the result of the selected operation and prints it formatted to two decimal places (e.g., "Result: 8.00").
- The application performs exactly one calculation and then exits.
- All unit tests pass, confirming correct behavior for valid operations, division by zero, and invalid numeric inputs.

