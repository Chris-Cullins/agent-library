---
name: review-implementing
description: Use before implementing a feature or fix. Evaluates implementation plans, identifies potential issues, and ensures alignment with requirements and best practices.
---

# Review Implementing

## Instructions

This skill helps you review and validate an implementation plan before writing code. Use this to catch potential issues early and ensure your approach aligns with requirements and best practices.

### Review Process

#### 1. Understand the Requirements

**Clarify the Goal:**
- What problem are we solving?
- What is the expected outcome?
- Who are the users/stakeholders?
- What are the acceptance criteria?

**Questions to Ask:**
- Is the requirement clearly defined?
- Are there ambiguities that need clarification?
- What are the edge cases?
- Are there non-functional requirements (performance, security, accessibility)?

#### 2. Evaluate the Proposed Approach

**Architecture Review:**
- Does this fit with the existing architecture?
- Are we using appropriate design patterns?
- Is the approach scalable?
- Does it introduce technical debt?

**Technology Choices:**
- Are we using the right libraries/frameworks?
- Do we need to add new dependencies?
- Are there existing solutions we should reuse?
- Is this technology well-supported and maintained?

**Data Flow:**
- How does data move through the system?
- Where is state managed?
- Are there potential race conditions?
- Is data validation happening at the right layers?

#### 3. Security Review

**Common Security Concerns:**
- [ ] Input validation and sanitization
- [ ] Authentication and authorization
- [ ] SQL injection prevention
- [ ] XSS (Cross-Site Scripting) prevention
- [ ] CSRF (Cross-Site Request Forgery) protection
- [ ] Sensitive data handling (passwords, tokens, PII)
- [ ] Rate limiting and abuse prevention
- [ ] Dependency vulnerabilities

**Questions:**
- Where are the trust boundaries?
- What user input is being processed?
- How are secrets/credentials managed?
- Are we exposing sensitive information?

#### 4. Performance Considerations

**Performance Review:**
- What is the expected load/traffic?
- Are there expensive operations (DB queries, API calls)?
- Is caching appropriate here?
- Could this cause performance bottlenecks?
- Are we doing unnecessary work?

**Optimization Opportunities:**
- Database query optimization (indexes, query structure)
- N+1 query problems
- Unnecessary re-renders (React, etc.)
- Large data transfers
- Blocking operations that could be async

#### 5. Testing Strategy

**Test Planning:**
- What tests are needed?
- Unit tests for business logic?
- Integration tests for APIs?
- E2E tests for critical flows?
- How will we test edge cases?

**Test Coverage:**
- Happy path scenarios
- Error conditions
- Edge cases and boundary conditions
- Concurrent/async behavior
- Backward compatibility

#### 6. Error Handling

**Error Strategy:**
- How are errors caught and handled?
- What happens when external services fail?
- Are error messages user-friendly?
- Is error logging sufficient for debugging?
- Are errors reported/monitored?

**Failure Modes:**
- Network failures
- Database unavailability
- Invalid user input
- Resource exhaustion
- Third-party API failures

#### 7. Maintainability

**Code Quality:**
- Is the code readable and well-structured?
- Are naming conventions followed?
- Is there adequate documentation?
- Is the complexity manageable?
- Can other developers understand this?

**Future Considerations:**
- How easy is this to modify later?
- Does it support future requirements?
- Is it over-engineered or under-engineered?
- What happens when requirements change?

#### 8. Dependencies and Integration

**Integration Points:**
- What external systems does this interact with?
- Are integration contracts well-defined?
- How do we handle API version changes?
- What if a dependency is unavailable?

**Dependency Management:**
- Are new dependencies justified?
- Are they actively maintained?
- What is their security track record?
- Do they have good documentation?

## Review Checklist

Use this checklist before starting implementation:

### Requirements
- [ ] Requirements are clear and unambiguous
- [ ] Acceptance criteria are defined
- [ ] Edge cases are identified
- [ ] Non-functional requirements considered

### Design
- [ ] Approach fits existing architecture
- [ ] Appropriate design patterns used
- [ ] No unnecessary complexity
- [ ] Scalability considered

### Security
- [ ] Input validation planned
- [ ] Authentication/authorization addressed
- [ ] Common vulnerabilities prevented
- [ ] Sensitive data handled properly

### Performance
- [ ] Performance requirements identified
- [ ] No obvious bottlenecks
- [ ] Efficient data access patterns
- [ ] Caching strategy if needed

### Testing
- [ ] Test strategy defined
- [ ] Coverage plan includes edge cases
- [ ] Test data requirements identified
- [ ] Testing approach is feasible

### Error Handling
- [ ] Error scenarios identified
- [ ] Graceful degradation planned
- [ ] Logging strategy defined
- [ ] User feedback considered

### Maintainability
- [ ] Code structure is clear
- [ ] Documentation needs identified
- [ ] Naming conventions planned
- [ ] Future changes considered

## Examples

### Example 1: New API Endpoint

```
Requirement: Add API endpoint for user profile updates

Review Questions:
✓ Authentication: How do we verify user identity?
✓ Authorization: Can users only update their own profile?
✓ Validation: What fields are allowed? Constraints?
✓ Rate limiting: Prevent abuse of update endpoint?
✓ Idempotency: Safe to retry failed requests?
✓ Audit: Log profile changes for security?
✓ Performance: Database index on user_id?
✓ Testing: How to test auth failure cases?

Identified Issues:
- Need to add rate limiting (20 requests/minute)
- Should validate email format on backend
- Must sanitize bio field to prevent XSS
- Add audit log for compliance

Updated Plan:
1. Add input validation middleware
2. Implement rate limiting
3. Add XSS sanitization
4. Create audit log entry
5. Write tests for all scenarios
```

### Example 2: Feature Implementation

```
Requirement: Add shopping cart functionality

Review Questions:
✓ State: Where is cart state stored (session, DB, localStorage)?
✓ Persistence: What happens on page refresh?
✓ Concurrency: What if user opens multiple tabs?
✓ Security: Can users modify cart prices?
✓ Performance: How to handle large carts efficiently?
✓ Edge cases: Out of stock items, price changes?

Identified Issues:
- Initial plan used localStorage only (loses cart on different device)
- No handling for out-of-stock items
- Price validation missing (security risk)

Updated Plan:
1. Store cart in database for logged-in users
2. Sync with localStorage for offline support
3. Validate prices on backend
4. Add inventory check before checkout
5. Handle race conditions with optimistic locking
```

### Example 3: Bug Fix

```
Bug: Form submission fails with special characters

Initial Fix Idea:
"Just remove special characters from input"

Review Questions:
✗ Wait - should we remove them or escape them?
✓ What special characters are actually problematic?
✓ Where is the validation failing (client/server)?
✓ Is this a display issue or storage issue?
✓ Could this affect existing data?

After Review:
- Issue is SQL injection vulnerability (not properly parameterized query)
- Removing characters loses user data (bad UX)
- Proper fix: Use parameterized queries

Better Plan:
1. Replace string concatenation with parameterized queries
2. Keep user input as-is (don't remove characters)
3. Add test cases for SQL injection attempts
4. Audit other queries for same vulnerability
```

## When to Use This Skill

- Before starting to implement a new feature
- When given a bug fix to implement
- Before making significant architectural changes
- When evaluating different implementation approaches
- When requirements seem unclear or incomplete
- Before committing to a technical solution
- When adding new dependencies or technologies

## Common Issues to Watch For

### Over-Engineering
- Adding unnecessary abstraction
- Premature optimization
- Solving problems you don't have yet

### Under-Engineering
- Skipping error handling
- No input validation
- Hard-coding values that should be configurable
- Ignoring security implications

### Integration Issues
- Not checking API contracts
- Assuming external services are always available
- Not handling version changes
- Missing error handling for external calls

### Data Issues
- Not considering data migration
- Missing database constraints
- No validation at data layer
- Inefficient queries

### UX Issues
- No loading states
- Poor error messages
- No feedback for user actions
- Accessibility overlooked

## Best Practices

### Start with Questions
Don't immediately jump to implementation. Ask:
- "What could go wrong?"
- "What are we not considering?"
- "Is there a simpler approach?"
- "What happens at scale?"

### Validate Assumptions
- "We assume X, but what if Y?"
- Test your mental model against reality
- Check documentation, don't guess

### Think About Users
- What is the user experience?
- What do they expect to happen?
- How do we handle failures gracefully?

### Consider the Team
- Can others understand this approach?
- Does it follow team conventions?
- Is it maintainable long-term?

### Document Decisions
- Why did we choose this approach?
- What alternatives did we consider?
- What trade-offs did we make?
