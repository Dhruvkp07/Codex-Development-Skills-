# Task 003 · Preserve a valid rate after a failed edit

**Goal** An admin can correct an invalid price without losing the saved value.

**Scope** Rate editor, update handler and their tests. Find the actual paths in the project map. Keep the public response format and page layout unchanged.

**Contract** In this example, a price must be greater than zero. Enforce the rule on the server. Show the error beside the input and keep the attempted value editable.

| Given a saved price of 100 | Expected result |
| --- | --- |
| Admin submits 125 | Reload shows 125 |
| Admin submits 0 or -1 | Validation error. Reload shows 100 |
| Signed-out user submits 125 | Request denied. Reload shows 100 |
| Save fails during a network interruption | No success message. Retry remains available |

**Verify** Run the handler tests and exercise the editor with test data. Report any row you could not check.
