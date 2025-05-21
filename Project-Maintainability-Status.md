# Issue 1

## Overall Maintainability Assessment:

 **Rating:** B (on a 6-point scale: A–F)  
 **Reason:** The project is technically well-structured, with a clear architecture and good practices, but there is room for improvement in API documentation and the integration of props like requestFocus.

## Knowledge Artifact Assessment

| Artifact                                    | Rating (Likert 1–5) | Justification                                                                                                           | Suggested Improvements                                                     |
| ------------------------------------------- | ------------------- | ----------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| **Source Code**                             | 4                   | Clean, modular, and well-organized code. The addition of `requestFocus` was easy to propagate thanks to this structure. | Add explanatory comments at key prop injection points.                     |
| **API Documentation**                       | 3                   | The official GoRouter documentation didn’t clearly mention `requestFocus`, even though it's supported.                  | Explicitly include all parameters in online docs and code comments.        |
| **Community Support**                       | 5                   | The issue was well received, with quick reviews and helpful feedback from maintainers.                                  | No critical improvements needed here.                                      |
| **Automated Testing**                       | 4                   | Tests cover main scenarios (default `true` and explicit `false`). Easy to follow and extend.                            | Could include indirect behavioral validation (e.g., visual focus test).    |
| **Contribution Guide / Submission Process** | 4       | Clear process, with structured reviews and well-defined guidelines.                                                                                                      | Minor friction when updating the version in pubspec.yaml; it might be worth automating.
 |


## Technical and Experience Insights

   - The propagation of the requestFocus parameter was straightforward thanks to the modular architecture and clear use of composed widgets.

   - The omission of this parameter was not easily detectable via static inspection, highlighting the importance of automated testing for less commonly used properties.

   - The added test is effective, but the visual behavior related to focus is not directly tested, which could allow future visual regressions.

## Concrete Recommendations

   - Improve the documentation of optional parameters (like requestFocus) in GoRouter, especially on the official website and in class-level comments.

   - Introduce visual or behavioral tests involving focus (e.g., checking which widget has FocusNode.hasFocus after navigation).

   - Automate validation related to pubspec.yaml updates in internal PRs (e.g., auto-incrementing versions).

   - Add labels or linter rules for properties that are not passed down to child widgets, enabling alerts during development.

# Issue 2

Overall Maintainability Assessment:

Rating: B (Scale: A–F)  
Reason: The fix demonstrates a clear understanding of the underlying mutability issue and applies a principled solution by enforcing immutability on the controller’s state snapshots. The architecture and implementation are sound, but the change raises important backward-compatibility considerations and requires careful communication and documentation to consumers of the API.



| Artifact                      | Rating (Likert 1–5) | Justification                                                                                             | Suggested Improvements                                                                                      |
| ----------------------------- | ------------------- | --------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| **Source Code**               | 4                   | Clean, concise override of getter and setter to ensure immutability; update method refactored properly.   | Add detailed code comments explaining why cloning is needed to avoid subtle bugs.                           |
| **API Documentation**         | 3                   | The behavioral change impacts existing users but is not clearly documented in the API.                    | Explicitly document the immutability guarantee and the behavioral difference from prior versions.           |
| **Community Support / Issue** | 5                   | The GitHub issue and PR discussion show engaged maintainers and reviewers offering constructive feedback. | Provide example usage snippets in the discussion to clarify expected behavior changes.                      |
| **Automated Tests**           | 4                   | New unit tests effectively capture the immutability guarantees and demonstrate regression protection.     | Add tests verifying listener notification semantics and performance impact.                                 |
| **Contribution Process / PR** | 4                   | Structured PR with clear code diffs, test additions, and discussion.                                      | Address reviewers’ concerns about consistency with other Flutter controllers (e.g., TextEditingController). |

## Technical and Experience Insights

   - The root problem arises from sharing a mutable Set<WidgetState> instance, causing surprising side effects when consumers hold onto old references.

   - The fix smartly clones on get/set to enforce immutable snapshots, which aligns with common state management best practices.

   - The change breaks the implicit mutation behavior, which some existing users might rely on for optimization or pattern matching.

   - Comparison with TextEditingController (and other Flutter controllers) shows inconsistency in behavior and raises the question of standardizing controller state mutability.

   - The performance impact is minimal but measurable; cloning sets on every read/write could add overhead in highly dynamic UI scenarios.

   - The addition of explicit unit tests to verify immutability prevents regressions and clarifies intended usage.


## Concrete Recommendations

  -  Improve API Documentation
    Clearly communicate that WidgetStatesController.value returns a fresh copy on every read and that update creates a new internal set to     guarantee immutability. Provide guidance on how to snapshot and compare state properly.

  -  Align Behavior with Flutter Controller Conventions
    Review similar Flutter controllers (like TextEditingController) for consistency and decide whether WidgetStatesController should match their mutability patterns or clearly diverge with rationale documented.

  -  Expand Test Coverage
    Add tests for edge cases (e.g., multiple rapid updates), listener notification behavior, and potential performance regressions.

  -  Consider Optional Immutable API
    If backward compatibility is a concern, explore adding an optional flag or a new constructor variant allowing users to opt-in/out of immutable behavior.

  -  Document Performance Considerations
    Note in the documentation any minor performance trade-offs due to cloning and advise users on best practices for high-frequency state updates.

## Issue 3

Rating: B (on a 6-point scale: A–F)  
Reason: The solution is well designed and addresses a clear gap in the Flutter ScaffoldMessenger API by enabling removal of specific queued snackbars. It maintains backward compatibility and keeps the internal queue management clean and efficient. However, minor improvements in documentation and API clarity could enhance usability and adoption

# Artifact Evaluation

| Artifact             | Rating (Likert 1–5) | Justification                                                                                                                                                                                        | Suggested Improvements                                                                                 |
| -------------------- | ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| **Source Code**          | 4                   | Code changes are minimal and modular, adding a single method that cleanly manipulates the existing queue without breaking existing behavior.                                                         | Add more detailed inline comments on queue management and completion semantics for future maintainers. |
| **API Documentation**    | 3                   | The proposal includes a new public method `removeSnackBar` with clear semantics, but official docs need to be updated to explicitly mention this new behavior and the `SnackBarClosedReason.remove`. | Expand official Flutter docs with examples and warnings about using `removeSnackBar` vs `.close()`.    |
| **Community Support**    | 5                   | The issue is well-acknowledged with active discussion, a clean PR, and no significant objections from maintainers so far.                                                                            | None needed at this time.                                                                              |
| **Automated Tests**      | 4                   | Comprehensive widget tests verify queued and active removal, as well as no-op scenarios, ensuring robustness.                                                                                        | Consider adding integration tests covering complex snackbar sequences in real apps.

 ## Technical and Experience Insights

   - The new removeSnackBar method elegantly solves the problem of removing a snackbar from the queue or immediately dismissing it if active, improving UX by allowing outdated notifications to be cancelled cleanly.

   - The approach respects backward compatibility by keeping .close() unchanged and providing an explicit, more powerful API method.

   - Using the existing queue structure avoids the need for additional data structures, keeping the performance impact minimal.

   - Completing the closed future with a distinct SnackBarClosedReason.remove adds clarity for consumers of the API to distinguish programmatic removals from user dismissals or timeouts.

   - Minor risk remains around developer misunderstanding of when to use .close() vs removeSnackBar; documentation and examples will be crucial to mitigate this

## Concrete Recommendations
 
 - Add removeSnackBar() to ScaffoldMessengerState
      introducing a new public method to allow removal of a specific SnackBar, whether queued or currently visible.

- Complete the controller’s closed future with SnackBarClosedReason.remove
      ensuring consistent and predictable callback behavior when a SnackBar is removed explicitly.

- No-op on already dismissed or unknown SnackBars
      guaranteeing safe usage without throwing, even when the controller is no longer active or in queue.

- Maintain backwards compatibility
      leaving existing close(), removeCurrentSnackBar(), and queue behavior unchanged unless removeSnackBar(...) is invoked.

- Add comprehensive tests
      validating new behavior for removing queued, active, and already-dismissed SnackBars through dedicated unit tests
