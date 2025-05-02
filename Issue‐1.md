# Issue Identification

**GitHub Fork** : The [link](https://github.com/KevynSM/packages) to the fork created to solve the issue.
  
**GitHub Issue**:   [[go_router] `requestFocus` not passed to Navigator in build](https://github.com/flutter/flutter/issues/166972)

**Problem**: The `requestFocus` property in `GoRouter` was not being forwarded to the underlying `Navigator` widget, breaking focus management during navigation.  

**Technical Impact**:  
- Default `requestFocus: true` behavior was lost  
- Explicit `requestFocus: false` overrides were ignored  

---

# Requirements  
**Functional Requirement**:  
- Propagate `requestFocus` from `GoRouter` to `Navigator` without modification  

**Behavioral Rules**:  

| Scenario                          | Expected Outcome                          |  
|-----------------------------------|-------------------------------------------|  
| `GoRouter()` (unspecified)        | `Navigator` receives `requestFocus: true` (default) |  
| `GoRouter(requestFocus: false)`   | `Navigator` receives `requestFocus: false` |  

---

# Source Code Files  
**Modified File**:  
`packages/go_router/lib/src/route_builder.dart`  

**Key Components**:  
1. **`RouteBuilder` class**  
   - Added `final bool requestFocus` constructor parameter  
2. **`_CustomNavigator` widget**  
   - Forwarded `requestFocus` to child `Navigator`  

---

# Design of the Fix  
**Solution Approach**:  
The fix required a direct parameter passthrough from `GoRouter` to the underlying `Navigator` widget. The `requestFocus` property needed to propagate through three layers:  
1. **`GoRouter`**: Receives the user-specified value (defaulting to `true`).  
2. **`RouteBuilder`**: Forwards the value to `_CustomNavigator`.  
3. **`Navigator`**: Finally applies the focus behavior.  

This ensures the original intent (automatic focus requests during navigation) is preserved unless explicitly disabled. The change is minimal and non-disruptive, maintaining backward compatibility.  

**UML Sequence Diagram**:  
![diagram](https://github.com/user-attachments/assets/1f4d53ba-6d02-419e-b4b8-f762cb79ca20)

**Key Design Decisions**:  
- **Minimalist**: Added only the necessary parameter forwarding.  
- **Transparent**: No side effects on existing navigation logic.  
- **Testable**: Verified through widget tests for both default and explicit values.  

---

# Fix Source Code and Pull Request  
**Key Changes (From [#9177](https://github.com/flutter/packages/pull/9177))**:  
![PR](https://github.com/user-attachments/assets/ece18ca5-4ab8-4a58-813b-a0fe6739bacf)


1. **`RouteBuilder` Constructor**: Added `requestFocus` parameter  
2. **`_CustomNavigator`**: Forwarded the parameter  
3. **`Navigator` Widget**: Final passthrough implemented  

**Impact**:  
- **Preserves Defaults**: `requestFocus: true` works as expected  
- **Honors Overrides**: Explicit `false` values are respected  
- **Non-Breaking**: No existing API changes  

**Verification**:  
Tests cover both default and explicit cases:  
![TESTS](https://github.com/user-attachments/assets/bd4733e1-4467-439d-8866-7b0a926bb121)

---

# PR Approval Status  
**Current Progress**:  
![COMMENT](https://github.com/user-attachments/assets/564bb998-17d9-4a9c-b449-ddf1df099847)
1. **Maintainer Approval**:  
   - "@chunhtai approved these changes"  
   - Positive review comment: “LGTM”  
   - Comment about `pubsec.yaml` was addressed immediately  

2. **Pending Items**:  
   - Awaiting second required approval  

**Next Steps**:  
- Address any remaining feedback  
- Await final review from second maintainer  