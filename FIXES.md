# Fixes

## Bug 1: App did not start (syntax error)

- File: src/models/ServiceRequest.js

- Why it happened: A comma was missing after the `priority` field, so the file could not be parsed.

- Fix: Added the comma.

## Bug 2: Students could use admin routes

- File: src/middleware/auth.js

- Why it happened: `requireAdmin` used `=` instead of `===`, so it set the role to admin and always passed.

- Fix: Compared the role with `===`.

## Bug 3: Any user could view any request

- File: src/routes/requests.js

- Why it happened: `GET /:id` did not check who owned the request.

- Fix: Added the owner-or-admin check, returning 403 otherwise.

## Bug 4: Password hash sent in responses

- File: src/models/User.js

- Why it happened: Register, login and `/me` returned the whole user document, including `password`.

- Fix: Added a `toJSON` transform that removes `password`.

## Bug 5: Status could skip steps

- File: src/utils/workflow.js

- Why it happened: `canTransition` accepted any later status.

- Fix: Only the next status in the life cycle is accepted.

## Bug 6: Wrong unresolved statistics

- File: src/routes/requests.js

- Why it happened: The query excluded only `Resolved`, so `Closed` requests were counted.

- Fix: Count only `Submitted`, `Assigned` and `In Progress`.

## Bug 7: Wrong error codes and leaked stack traces

- File: src/middleware/errorHandler.js

- Why it happened: Invalid ids and values returned 500, and every error response included the stack trace.

- Fix: Return 400 or 409 for these errors, a generic message for 500, and no stack.

## Warning 1: Duplicate schema index

- File: src/models/User.js

- Why it happened: `email` was indexed by both `unique: true` and `userSchema.index()`.

- Fix: Removed the extra `userSchema.index()` call.
