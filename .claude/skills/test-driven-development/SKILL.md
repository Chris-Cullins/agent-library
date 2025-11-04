---
name: test-driven-development
description: Use when implementing any feature or bugfix. Guides writing tests before implementation code to ensure test coverage and prevent regressions.
---

# Test-Driven Development

## Instructions

This skill guides you through the test-driven development (TDD) workflow. Use this whenever implementing new features or fixing bugs to ensure proper test coverage.

### TDD Workflow

1. **Understand the Requirement**
   - Clarify what needs to be implemented or fixed
   - Identify expected behavior and edge cases
   - Determine what framework/tools are used for testing

2. **Write the Test First**
   - Write a failing test that describes the desired behavior
   - Include test cases for:
     - Happy path (expected normal usage)
     - Edge cases (boundary conditions)
     - Error conditions (invalid inputs)
   - Run the test to confirm it fails for the right reason

3. **Implement the Minimum Code**
   - Write just enough code to make the test pass
   - Focus on functionality, not optimization
   - Keep it simple and readable

4. **Run All Tests**
   - Verify the new test passes
   - Ensure existing tests still pass (no regressions)
   - If tests fail, debug and fix before proceeding

5. **Refactor (Optional)**
   - Clean up the implementation if needed
   - Improve code structure and readability
   - Run tests again after refactoring
   - Only refactor if tests are green

6. **Repeat**
   - Continue the cycle for the next piece of functionality

### Key Principles

- **Red-Green-Refactor**: Always start with a failing test (red), make it pass (green), then refactor
- **Small Steps**: Implement one test at a time, focusing on incremental progress
- **Test Coverage**: Aim for comprehensive coverage of functionality
- **Fast Feedback**: Run tests frequently to catch issues early
- **Documentation**: Tests serve as living documentation of how code should behave

## Examples

### Example 1: Adding a New Function

```
User: "Add a function to calculate the total price with tax"

1. Write test first:
   test('calculateTotalWithTax should add tax to price', () => {
     expect(calculateTotalWithTax(100, 0.1)).toBe(110);
     expect(calculateTotalWithTax(0, 0.1)).toBe(0);
     expect(calculateTotalWithTax(100, 0)).toBe(100);
   });

2. Run test (it fails - function doesn't exist)

3. Implement:
   function calculateTotalWithTax(price, taxRate) {
     return price * (1 + taxRate);
   }

4. Run test (it passes)

5. Refactor if needed
```

### Example 2: Fixing a Bug

```
User: "The login function doesn't handle empty passwords"

1. Write test for the bug:
   test('login should reject empty password', async () => {
     await expect(login('user@example.com', '')).rejects.toThrow('Password required');
   });

2. Run test (it fails - bug is confirmed)

3. Fix the bug:
   async function login(email, password) {
     if (!password) {
       throw new Error('Password required');
     }
     // ... rest of login logic
   }

4. Run test (it passes)
```

## When to Use This Skill

- Implementing any new feature or functionality
- Fixing bugs (write a test that reproduces the bug first)
- Refactoring existing code (write tests first if they don't exist)
- Adding new API endpoints or functions
- Whenever you want to ensure code quality and prevent regressions

## Testing Frameworks Reference

Common testing frameworks you might encounter:
- **JavaScript/TypeScript**: Jest, Vitest, Mocha, Jasmine
- **Python**: pytest, unittest
- **Go**: testing package
- **Rust**: built-in test framework
- **Java**: JUnit, TestNG
- **Ruby**: RSpec, Minitest

Adapt the syntax and conventions to match the project's testing framework.
