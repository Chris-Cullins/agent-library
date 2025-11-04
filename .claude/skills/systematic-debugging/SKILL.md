---
name: systematic-debugging
description: Use when encountering any bug, test failure, or unexpected behavior. Provides a structured approach to debugging with clear steps for investigation.
---

# Systematic Debugging

## Instructions

This skill provides a methodical approach to debugging issues. Follow these steps when encountering bugs, test failures, or unexpected behavior.

### Debugging Process

#### 1. Reproduce the Issue

- **Confirm the bug**: Verify the issue actually exists
- **Document symptoms**: Note exactly what is happening vs. what should happen
- **Identify conditions**: Determine when it occurs (always, sometimes, specific inputs)
- **Minimal reproduction**: Find the simplest way to trigger the issue
- **Create a test**: Write a failing test that demonstrates the bug

#### 2. Gather Information

Before diving into code changes, collect data:

- **Error messages**: Read the complete error message and stack trace
- **Logs**: Check application logs for relevant entries
- **Environment**: Note OS, versions, dependencies, configuration
- **Recent changes**: What changed recently that might have introduced this?
- **Affected scope**: Is it isolated or affecting multiple areas?

#### 3. Form a Hypothesis

Based on the information gathered:

- **What is the root cause?** Form a specific theory
- **Where in the code?** Identify the likely location
- **Why is it happening?** Understand the mechanism
- **What would fix it?** Conceptualize a solution

#### 4. Test Your Hypothesis

- **Add logging/debugging**: Insert print statements or use a debugger
- **Trace execution**: Follow the code path through the problem area
- **Check assumptions**: Verify your understanding is correct
- **Isolate variables**: Change one thing at a time
- **Compare expected vs actual**: At each step, verify values match expectations

#### 5. Implement the Fix

Once you've confirmed the root cause:

- **Make minimal changes**: Fix only what needs fixing
- **Verify the fix**: Run the test that demonstrated the bug
- **Check for regressions**: Run the full test suite
- **Add tests**: Ensure this bug can't happen again unnoticed

#### 6. Document and Reflect

- **Document the fix**: Explain what was wrong and how it was fixed
- **Add comments**: If the bug was subtle, add explanatory comments
- **Update tests**: Ensure test coverage for this scenario
- **Learn**: What could prevent similar bugs in the future?

### Debugging Techniques

#### Binary Search Debugging
- Use when unsure where the bug is located
- Comment out half the code, see if bug persists
- Narrow down to smaller sections iteratively

#### Rubber Duck Debugging
- Explain the code line-by-line out loud
- Often reveals logical errors or assumptions

#### Differential Debugging
- Compare working vs broken state
- Use git bisect to find when the bug was introduced
- Compare different inputs to find the pattern

#### Logging Strategy
```
# Add strategic log points
console.log('Input:', input);
console.log('After transformation:', transformed);
console.log('Before operation:', state);
console.log('After operation:', newState);
```

#### Debugger Usage
- Set breakpoints at key locations
- Step through code line by line
- Inspect variable values at each step
- Watch expressions to track changes

### Common Debugging Patterns

#### Null/Undefined Errors
```
TypeError: Cannot read property 'x' of undefined

Check:
- Is the object being created/initialized?
- Is the async data loaded before access?
- Is the optional chaining needed (obj?.x)?
```

#### Off-by-One Errors
```
Check:
- Array indices (0-based vs 1-based)
- Loop boundaries (< vs <=)
- String slicing ranges
```

#### Race Conditions
```
Check:
- Async operations completing in order
- State updates happening concurrently
- Missing await keywords
- Proper use of locks/mutexes
```

#### Type Mismatches
```
Check:
- String vs Number ("5" vs 5)
- null vs undefined
- Array vs single value
- Boolean coercion (0, "", null are falsy)
```

## Examples

### Example 1: Test Failure

```
Test failure: "Expected 5 but got 6"

1. Reproduce: Run the specific test, confirm it fails
2. Gather info: Read test code, check what it's testing
3. Hypothesis: Function is adding 1 too many
4. Test: Add console.log in the function to see intermediate values
5. Fix: Identify the +1 error, correct it
6. Verify: Test passes, no regressions
```

### Example 2: Production Bug

```
User report: "Can't submit form with special characters"

1. Reproduce: Try form with special chars, confirm issue
2. Gather info: Check browser console, network tab, server logs
3. Hypothesis: Form validation rejecting valid input
4. Test: Add logging to validation function
5. Fix: Update regex to allow special characters
6. Verify: Form submits successfully, add test for special chars
```

### Example 3: Performance Issue

```
Report: "Page loads slowly after recent deployment"

1. Reproduce: Measure page load time, confirm slowness
2. Gather info: Check Chrome DevTools Performance tab, identify bottleneck
3. Hypothesis: New database query is unoptimized
4. Test: Log query execution time, analyze query plan
5. Fix: Add database index or optimize query
6. Verify: Measure improved load time
```

## When to Use This Skill

- Any test is failing
- Application crashes or throws errors
- Unexpected behavior in production or development
- Performance issues or slowdowns
- Integration problems between components
- When you're stuck and not sure where to start debugging

## Debugging Tools Reference

### Browser DevTools
- **Console**: View logs and errors
- **Sources**: Set breakpoints, step through code
- **Network**: Inspect API calls and responses
- **Performance**: Profile execution and identify bottlenecks

### Command Line
- **debugger statements**: Pause execution in browser
- **console.log/print**: Quick inspection of values
- **Node --inspect**: Debug Node.js applications
- **curl/httpie**: Test API endpoints

### IDE Features
- **Breakpoints**: Pause at specific lines
- **Watch expressions**: Monitor variable values
- **Call stack**: See function call chain
- **Variable inspection**: Examine scope and values

### Git Tools
- **git bisect**: Find commit that introduced a bug
- **git diff**: Compare working vs broken versions
- **git log**: Review recent changes
