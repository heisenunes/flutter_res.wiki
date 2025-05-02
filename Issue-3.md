# Issue Identification

**GitHub Fork** : The [link](https://github.com/heisenunes/flutter_res) to the fork created to solve the issue.
  
**GitHub Issue**:   [Add removeSnackBar function for removing a specific snackbar from the queue](https://github.com/flutter/flutter/issues/168211)

**Problem**: There is no way to remove a specific queued `SnackBar` once it’s been enqueued but not yet displayed (or after it has already dismissed itself). Calling `.close()` only works on the currently visible `SnackBar`; attempts to close one further back in the queue throw:

```dart
final sb1 = ScaffoldMessenger.of(context).showSnackBar(...);
final sb2 = ScaffoldMessenger.of(context).showSnackBar(...);
final sb3 = ScaffoldMessenger.of(context).showSnackBar(...);
sb2.close(); // throws because sb2 is not the active SnackBar
```

**Technical Impact**:  
- Uncaught exceptions when trying to close a non-active snack bar.
- Poor UX: Unable to cancel outdated or no-longer-relevant messages before they appear.
- Workarounds required (try/catch, flush entire queue) that are clumsy and break user expectations.
- Inconsistent API: removeCurrentSnackBar exists for the active item, but nothing for arbitrary queued items.

---

# Requirements  
**Functional requirements**:

1. `removeSnackBar(...)` **API**

   - New method on `ScaffoldMessengerState`:

```dart
void removeSnackBar(ScaffoldFeatureController<SnackBar, SnackBarClosedReason> controller);
```

2. Queue removal
   - If the target `SnackBar` is queued but not yet displayed, it must be removed so it never appears.

3. Immediate dismissal
   - If the target `SnackBar` is currently visible, it must be dismissed immediately (equivalent to `.close()`).

4. Callback semantics
   -  The removed SnackBar’s closed future completes with `SnackBarClosedReason.remove`.

5. Preserve other items
   - All other enqueued snackbars maintain their order and behavior.

**Non-functional requirements**
- **Backward compatibility:** Existing `.showSnackBar()`, `.close()`, and `.removeCurrentSnackBar()` behaviors remain unchanged.
- **Performance:** Removing one item from the queue should be O(n) in the queue length (negligible for typical UI scenarios).
- **Thread-safety / async safety:** Safe to call from any async callback without race conditions.
- **Minimal footprint:** No new public classes; reuse existing queue and controller types.

**Behavioral Rules**:  

- Calling `removeSnackBar(controller)` on a queued item removes it quietly, without affecting the currently displayed or other queued snackbars.
- Calling `removeSnackBar(controller)` on the active item dismisses it immediately (fires its closed future).
- Calling `removeSnackBar(controller)` on an already-dismissed or unknown controller is a no-op (no exception).

Scenario: 

```dart
final sb1 = ScaffoldMessenger.of(context).showSnackBar(SnackBar(content: Text("one")));
final sb2 = ScaffoldMessenger.of(context).showSnackBar(SnackBar(content: Text("two")));
final sb3 = ScaffoldMessenger.of(context).showSnackBar(SnackBar(content: Text("three")));

// sb1 displays first, then sb2, then sb3.
// We decide that "two" is no longer relevant:
ScaffoldMessenger.of(context).removeSnackBar(sb2);
```


- Expected outcome:
 1. sb1 displays, then on dismiss sb3 displays next (skipping “two”).
 2. sb2.closed future completes with `SnackBarClosedReason.remove`.
 3. No exception is thrown.
 
- Actual outcome before fix:
  - Calling sb2.close() throws because it isn’t the active SnackBar.
  - There is no removeSnackBar(...), so “two” still appears in the queue (unless you flush them all).


---

# Source Code Files

**Modified File**:  `packages/flutter/lib/src/material/scaffold.dart`

**Key Components**:
  - `ScaffoldMessengerState._snackBars`
     The internal queue that holds pending `SnackBar` controllers.

  - `removeSnackBar(...)`
     New public method on ScaffoldMessengerState that:

   1. Scans the `_snackBars` queue for the given controller and, if found, removes it before display.
   2. If the controller corresponds to the currently visible SnackBar (the head of the queue), delegates to `removeCurrentSnackBar(reason: SnackBarClosedReason.remove)`.
   3. Completes the controller’s future with `SnackBarClosedReason.remove`.

**New Tests File**: `packages/flutter/test/material/scaffold_test.dart`  

**Key Components**:
  - **Test “removeSnackBar removes queued SnackBar before display”**
     Verifies that a SnackBar enqueued but not yet shown never appears and its closed future completes with the `remove` reason.
  - **Test “removeSnackBar dismisses active SnackBar immediately”**
     Shows a SnackBar, calls `removeSnackBar` on its controller, and confirms it disappears at once.
  - **Test “removeSnackBar is a no-op on unknown or already-dismissed controllers”**
     Ensures calling the API on a controller not in the queue or already closed does nothing and throws no exception.

---

# Design of the Fix  
**Solution Approach**:  
  1. **Queue removal (O(n))**
     - Check if the given controller exists in the pending‐SnackBar list (`_snackBars`).
     - If found, remove it, complete its `closed` future with `SnackBarClosedReason.remove`, and return.

  2. **Active dismissal**
     - Otherwise, if the controller is currently visible (first in `_snackBars`), call the existing `removeCurrentSnackBar(reason: SnackBarClosedReason.remove)` to animate it out.

  3. **Silent no-op**
     - If the controller is neither queued nor active, do nothing (maintaining backward compatibility and avoiding errors).

**UML Sequence Diagram**:  
![diagram](https://github.com/user-attachments/assets/4370900b-e847-4539-be69-7ed0032fa61d)

**Key Design Decisions**:  
- **Reuse existing queue:** No new data structures; simply manipulate the `_snackBars` list.
- **Single API:** One `removeSnackBar(controller)` method handles both queued and active cases.
- **Consistent semantics:** All removed or dismissed controllers complete with the same `remove` reason, distinguishing this action from user‐dismiss or timeout.
- **Backward compatible:** Original `.close()` and `.removeCurrentSnackBar()` behaviors remain untouched.

---

# Fix Source Code and Pull Request  
**Key Changes (From [#168253](https://github.com/flutter/flutter/pull/168253))**:  
![changes](https://github.com/user-attachments/assets/75ed5447-159e-442a-83bc-e737a739fed9)

- Added `ScaffoldMessengerState.removeSnackBar(...)` right after existing snackBar‐management methods.
- Updated internal logic to scan and prune the queued controllers list.
- New tests in `scaffold_test.dart` validating both queued and active removal paths.

### Impact

- Public API: Introduces `removeSnackBar(...)` on `ScaffoldMessengerState`.
- Behavior: Non-breaking; existing SnackBar flows unchanged unless the new API is invoked.
- Performance: Single‐pass list removal, O(n) in the number of queued snackbars (negligible in practice).

**Verification**:  
- **New unit test:**
![test1](https://github.com/user-attachments/assets/8c1639a3-6849-4186-9213-9bbd5b687e6c)
![tes2](https://github.com/user-attachments/assets/197ae9c1-94ea-4457-8c53-32462884bc5c)
![test3](https://github.com/user-attachments/assets/04128645-9de6-464f-8a38-1ebb5d69f906)

---

# PR Approval Status

![PR](https://github.com/user-attachments/assets/1ff824b8-e17d-434e-9d2c-48dbfd0d719c)

- **Overall Feedback:** No reviews or comments have been submitted yet.
- **Current State:** 
   - All new and existing tests are passing.
   - Pre-launch checklist is nearly complete (still need CLA signature and doc updates).
- **Next Steps:**  
   - Sign the CLA and add any missing documentation comments (///).
   - Once feedback arrives, iterate on the implementation or tests as needed and request a follow-up review.
