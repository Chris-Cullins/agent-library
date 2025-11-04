---
name: root-cause-tracing
description: Use when errors occur deep in execution and you need to trace back to find the original trigger. Helps identify the true source of complex bugs.
---

# Root Cause Tracing

## Instructions

This skill helps you trace errors back to their root cause, especially when errors manifest deep in the execution stack but originate elsewhere. Use this when the immediate error location is just a symptom, not the actual problem.

### Root Cause Analysis Process

#### 1. Identify the Symptom

**Document What You See:**
- What is the error message?
- Where does the error occur (stack trace)?
- What operation was being attempted?
- What is the actual failure mode?

**Example:**
```
Error: Cannot read property 'name' of undefined
  at UserProfile.render (UserProfile.js:45)
  at ReactComponent.render (react.js:123)
```

**Initial Observation:**
- Symptom: `undefined` value being accessed
- Location: UserProfile component, line 45
- But WHY is it undefined?

#### 2. Trace Backwards Through the Stack

**Follow the Call Chain:**

Work backwards from the error:
1. Where did the undefined value come from?
2. What function/component passed it here?
3. Where was it supposed to be defined?
4. What process failed to define it?

**Stack Trace Analysis:**
```
Error at: UserProfile.render (line 45)
Called by: App.render (line 30)
Called by: Router.renderRoute (line 100)

Check each level:
- UserProfile: Receives props.user
- App: Passes user={currentUser}
- Router: Doesn't handle user at all

Root cause likely in: How App gets currentUser
```

#### 3. Trace the Data Flow

**Follow the Data:**

Track the problematic value through its lifecycle:

1. **Where is it created?**
   - Initial value assignment
   - Constructor, initialization
   - Default values

2. **How is it transformed?**
   - Functions that process it
   - Middleware or transformers
   - Data parsing/serialization

3. **Where is it passed?**
   - Function arguments
   - Component props
   - API responses
   - Event handlers

4. **Where does it fail?**
   - The point where assumption breaks
   - Missing validation
   - Race condition

**Example Data Flow:**
```
API Response → parseUser() → setCurrentUser() → App state → UserProfile props
                    ↑
            Root cause here: parseUser returns undefined
                          when API response is malformed
```

#### 4. Ask the "5 Whys"

**Iterative Questioning:**

Keep asking "why" until you reach the root cause:

1. **Why** does UserProfile receive undefined?
   - Because App's currentUser state is undefined

2. **Why** is currentUser undefined?
   - Because parseUser() returned undefined

3. **Why** did parseUser() return undefined?
   - Because the API response was missing the 'user' field

4. **Why** was the 'user' field missing?
   - Because the API endpoint returned an error response

5. **Why** did the API return an error?
   - Because the auth token expired (ROOT CAUSE!)

**The Fix:**
Handle expired tokens before making API calls, not after parsing fails.

#### 5. Identify Triggers and Preconditions

**What Triggers the Bug?**

- Specific user actions
- Particular data states
- Timing/race conditions
- Environmental factors

**What Are the Preconditions?**

- System state before the error
- Data that must be present/absent
- Sequence of events
- Configuration settings

**Example:**
```
Bug only occurs when:
1. User is logged in
2. Their session is >24 hours old
3. They navigate directly to /profile
4. AND the token refresh request fails

Root cause: Token refresh failure not handled, leads to invalid API responses
```

#### 6. Differentiate Cause from Effect

**Symptoms vs. Root Cause:**

| Symptom (Effect) | Root Cause |
|-----------------|------------|
| Null pointer error | Missing validation on user input |
| Slow page load | N+1 database query in loop |
| UI not updating | Forgot to clone object before mutation |
| Memory leak | Event listener not removed on unmount |
| Race condition | Async operation not awaited |

**Questions to Ask:**
- Is this the problem, or a result of the problem?
- Would fixing this specific line prevent the issue?
- Or would the issue just manifest differently?

#### 7. Use Debugging Tools for Tracing

**Add Strategic Logging:**
```javascript
// Trace the data through the flow
console.log('1. API Response:', response);
console.log('2. After parsing:', parsed);
console.log('3. Before setState:', value);
console.log('4. Current state:', state);
console.log('5. Props received:', props);
```

**Use Debugger Strategically:**
- Set breakpoint at error location
- Step backward through call stack
- Inspect variables at each level
- Identify where assumption breaks

**Check the Timeline:**
```javascript
// Add timestamps to understand sequence
console.log('[0ms] Component mounted');
console.log('[5ms] Fetching user data');
console.log('[100ms] Data received');
console.log('[102ms] setState called');
console.log('[105ms] Render triggered');
// When does it fail?
```

#### 8. Consider System-Level Factors

**Environment Issues:**
- Configuration differences (dev vs prod)
- Missing environment variables
- Different dependency versions
- Database schema mismatches
- Network conditions

**Timing Issues:**
- Race conditions in async code
- Event timing and ordering
- Component lifecycle timing
- Animation frame timing

**State Issues:**
- Stale closures
- Shared mutable state
- Cache invalidation
- State synchronization

## Tracing Patterns

### Pattern 1: The Null/Undefined Chain

```
Error: Cannot read property 'x' of undefined

Trace:
1. obj.nested.value.x - where is undefined?
2. obj.nested.value is undefined
3. obj.nested exists but value is missing
4. value should come from API response
5. API response doesn't include 'value' field
6. API changed contract without notice

Root Cause: API contract changed
Fix: Add defensive checks OR coordinate API versioning
```

### Pattern 2: The State Mutation Issue

```
Error: Data not updating in UI

Trace:
1. UI shows old data after update
2. State appears to change in console
3. But React doesn't re-render
4. State object mutated directly (not cloned)
5. React's shallow comparison doesn't detect change

Root Cause: Direct state mutation
Fix: Create new object/array on update
```

### Pattern 3: The Async Race Condition

```
Error: Intermittent failures, data sometimes missing

Trace:
1. Sometimes works, sometimes fails
2. Faster connections more likely to fail
3. Component uses data before it's loaded
4. useEffect doesn't wait for async fetch
5. No loading state or data check

Root Cause: Rendering before async data loads
Fix: Add loading state, conditional rendering
```

### Pattern 4: The Cascading Failure

```
Error: Database connection failed

Trace:
1. DB connection fails
2. Because connection pool exhausted
3. Because connections not being released
4. Because error handler doesn't close connection
5. Because try-finally block missing

Root Cause: Resource leak in error path
Fix: Always release resources in finally block
```

### Pattern 5: The Configuration Error

```
Error: Feature X not working in production

Trace:
1. Works in dev, fails in prod
2. Environment variables differ
3. Feature flag disabled in prod
4. But deployment script doesn't set it
5. Because .env.production was in .gitignore

Root Cause: Missing production configuration
Fix: Document required env vars, check in deployment
```

## Examples

### Example 1: TypeError in Deep Component

```
Error: Cannot destructure property 'id' of 'undefined'
Location: UserCard.js:12

Immediate Problem:
const { id, name } = user; // user is undefined

Trace Backwards:
UserCard gets user from props ← UserList ← UsersPage ← API call

Check API call:
fetch('/api/users')
  .then(res => res.json())
  .then(data => setUsers(data))

Issue: API returns { users: [...] } but code expects [...]

Root Cause: Mismatch between API response shape and expected format
Fix: setUsers(data.users) instead of setUsers(data)
```

### Example 2: Database Query Failure

```
Error: Column 'email_address' does not exist

Trace:
1. Query fails on 'email_address' column
2. Database has 'email' column, not 'email_address'
3. ORM model defines field as 'email_address'
4. Recent migration renamed it
5. ORM model not updated after migration

Root Cause: Model out of sync with database schema
Fix: Update ORM model to match migration
```

### Example 3: Performance Degradation

```
Symptom: Page becomes extremely slow over time

Trace:
1. CPU usage increases continuously
2. Memory usage growing
3. Event listeners accumulating
4. Component adds listener in useEffect
5. useEffect has no cleanup function
6. Every re-render adds another listener

Root Cause: Event listener memory leak
Fix: Return cleanup function from useEffect
```

## When to Use This Skill

- Error occurs deep in the call stack
- The error location seems like a symptom, not the cause
- "This shouldn't be possible" errors
- Intermittent or hard-to-reproduce bugs
- Errors that only occur in specific conditions
- When fixing the immediate error doesn't prevent recurrence
- Complex bugs involving multiple systems

## Best Practices

### Be Methodical
- Don't jump to conclusions
- Follow the evidence
- Document your findings as you trace

### Question Assumptions
- "This should always be defined"
- "The API always returns this"
- "Users won't do that"
- Challenge these assumptions

### Look for Patterns
- Does it always fail the same way?
- Are there common preconditions?
- Similar bugs in the codebase?

### Consider Timing
- When did this start happening?
- What changed recently?
- Code, dependencies, data, infrastructure?

### Think Systemically
- How do the pieces fit together?
- What are the dependencies?
- Where are the trust boundaries?

## Tools for Root Cause Analysis

- **Stack traces**: Show the call chain
- **Debugger**: Step through execution
- **Logging**: Track data flow
- **Git blame/log**: Find when code changed
- **Git bisect**: Find commit that introduced bug
- **Profilers**: Identify performance bottlenecks
- **Network tab**: Inspect API calls
- **Database logs**: Check query execution

## Common Root Causes

1. **Invalid assumptions** about data, state, or behavior
2. **Missing error handling** allowing errors to cascade
3. **Race conditions** in async code
4. **State mutations** causing unexpected behavior
5. **Resource leaks** (memory, connections, handles)
6. **Configuration mismatches** between environments
7. **API contract changes** breaking integrations
8. **Dependency updates** introducing breaking changes
9. **Data migration issues** causing schema mismatches
10. **Missing validation** allowing invalid data through
