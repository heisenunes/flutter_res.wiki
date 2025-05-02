# Issue Identification

**GitHub Fork** : The [link](https://github.com/heisenunes/flutter_res) to the fork created to solve the issue.
  
**GitHub Issue**:   [WidgetStatesController.update modifies existing set instead of creating a set](https://github.com/flutter/flutter/issues/167916)

**Problem**: When you call `controller.update(...)`, the controller’s internal `Set<WidgetState>` is modified in place. Any existing references to `controller.value` will observe this mutation, making it impossible to snapshot the previous state. In other words, code like:

```dart
final original = controller.value;
controller.update(WidgetState.pressed, true);
print(original); // unexpectedly prints `{WidgetState.pressed}`
```

mutates original even though it was intended to remain the empty set.  

**Technical Impact**:  
- **Broken immutability assumptions:** Consumers expecting controller.value to behave like an immutable snapshot cannot trust comparisons or hash-based collections.  
- **Comparison bugs:** setEquals(original, controller.value) will always return true, even when the controller’s state has changed.
- **State management errors:** Downstream logic that diffs old vs. new state (e.g., for animations, logging, or undo stacks) will misfire or skip necessary updates.
- **Unexpected side-effects:** Any code holding onto a prior Set reference will see it change under the hood, leading to hard-to-diagnose race conditions or UI glitches.

---

# Requirements  
**Functional requirements**:  
1. Immutable updates: Each call to update(state, enabled) must allocate a fresh Set<WidgetState> reflecting the new state, and assign it to controller.value.
2. Correct inclusion/exclusion:
   - If enabled == true, the new set must contain state.
   - If enabled == false, the new set must omit state.

**Non-functional requirements**
- Performance: Creating a new Set per update should not degrade performance measurably; use efficient Set cloning or structural sharing where possible.
- API compatibility: The change must be backwards-compatible (no new public APIs) and preserve existing stream/listener semantics.
- Test coverage: New unit tests must verify both mutation behavior and immutability guarantees.

**Behavioral Rules**:  

Scenario: 

```dart
final controller = WidgetStatesController();
final original   = controller.value;      // original is {}
controller.update(WidgetState.pressed, true);
final updated    = controller.value;      // updated is {WidgetState.pressed}
```

- Expected outcome:
  - original remains {}
  - updated is {WidgetState.pressed}
  - identical(original, updated) is false
  - setEquals(original, updated) is false

- Actual outcome before fix:
  - original is {WidgetState.pressed} (mutated)
  - updated is {WidgetState.pressed}
  - identical(original, updated) is true
  - setEquals(original, updated) is true
---

# Source Code Files

**Modified File**:  
`packages/flutter/lib/src/widgets/widget_state.dart`

**Key Components**:  
1. **Getter override**  
   -  
     ```dart
     @override
     Set<WidgetState> get value => <WidgetState>{...super.value};
     ```  
     Ensures every read of `value` returns a fresh `Set`.  

2. **Setter override**  
   -  
     ```dart
     @override
     set value(Set<WidgetState> newValue) {
       super.value = <WidgetState>{...newValue};
     }
     ```  
     Stores a clone of the incoming set, preserving immutability of previous snapshots.  

3. **Refactored `update(...)`**  
   -  
     ```diff
     - final bool valueChanged = add ? value.add(state) : value.remove(state);
     + final Set<WidgetState> mutable = super.value;
     + final bool valueChanged = add
     +     ? mutable.add(state)
     +     : mutable.remove(state);
     + super.value = mutable;
     ```  
     Clones before mutating and reassigns, so `controller.value` updates without altering old references.

**New Test File**:  
`packages/flutter/test/widgets/widget_states_controller_test.dart`

**Key Components**:  
1. **`WidgetStatesController original reference` test**  
   -  
     ```dart
     test('WidgetStatesController original reference', () {
       final controller = WidgetStatesController();
       final Set<WidgetState> original = controller.value;
       expect(original.isEmpty, true);

       controller.update(WidgetState.pressed, true);

       expect(controller.value.contains(WidgetState.pressed), true);
       expect(original, isEmpty,
         reason: 'Original reference should remain empty after update.');
     });
     ```  
     Verifies that snapshots taken before `update()` remain unchanged.

---

# Design of the Fix  
**Solution Approach**:  
To guarantee immutability of snapshots taken from `controller.value`, we:

1. **Override the public accessor**  
   - **Getter** returns a fresh copy of the internal set:  
     ```dart
     @override
     Set<WidgetState> get value => <WidgetState>{...super.value};
     ```
   - **Setter** also stores a copy of the incoming set:  
     ```dart
     @override
     set value(Set<WidgetState> newValue) {
       super.value = <WidgetState>{...newValue};
     }
     ```

2. **Refactor `update(...)` to clone before mutating**  
   ```diff
   - final bool valueChanged = add ? value.add(state) : value.remove(state);
   + final Set<WidgetState> mutable = super.value;
   + final bool valueChanged = add
   +     ? mutable.add(state)
   +     : mutable.remove(state);
   + super.value = mutable;
  
3. Notify listeners only after assigning the new copy, preserving existing notification behavior.

**UML Sequence Diagram**:  
![diagram](https://github.com/user-attachments/assets/a9be6e4a-af47-443d-bd61-167298336234)

**Key Design Decisions**:  
- **Minimal invasiveness:** No new public APIs; only overrides and a small diff in update.
- **Transparency:** Behavior for consumers who re-read value remains the same; only stale references now remain unchanged.
- **Performance-conscious:** Copies only a small Set<WidgetState>; overhead is negligible given typical set sizes.
- **Testable:** New unit test validates immutability without altering existing tests or coverage.

---

# Fix Source Code and Pull Request  
**Key Changes (From [#167942](https://github.com/flutter/flutter/pull/167942))**:  
![changes](https://github.com/user-attachments/assets/5df504f5-27e5-4587-92f3-6958fc6e99f2)


1. **Override Getter & Setter** in `widget_state.dart` to ensure every read or write of `value` works on a fresh `Set`.
2. **Modified the `update` method** by replacing in-place mutation with a clone-and-assign pattern.

### Impact
- **Immutability guaranteed:** Snapshots of `controller.value` taken before an update no longer change.
- **Minimal performance cost:** One extra set clone per read/write, negligible for typical widget-state set sizes.

**Verification**:  
- **New unit test:** `packages/flutter/test/widgets/widget_states_controller_test.dart`
![test](https://github.com/user-attachments/assets/6ba5b1d0-acc1-4a6a-80d6-dce39164f63e)

---

# PR Approval Status

![review](https://github.com/user-attachments/assets/8b8dfa92-c821-4f9a-85f0-bbd9d220f1ad)

- **Reviewer:** @Piinks
  - **Overall Feedback:**  
    - “I’m not sure this change is desirable— it breaks existing behavior that users may already rely on, and the current in-place mutation mirrors other framework constructs.”  
    - Requested guidance on consistency, referencing how `TextEditingController` handles similar patterns.  
- **Current State:** Changes requested, awaiting clarification and alignment on desired behavior.
- **Next Steps:**  
 1. Review @Piinks’s guidance and the `TextEditingController` example.
 2. Decide whether to adjust the implementation or add documentation/tests to justify the immutability change.
 3. Push updates and request a follow-up review.
