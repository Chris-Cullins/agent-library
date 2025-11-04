---
name: finishing-a-development-branch
description: Use when ready to complete work on a feature branch. Guides through final checks, testing, documentation, and PR creation.
---

# Finishing a Development Branch

## Instructions

This skill provides a comprehensive checklist for completing work on a development branch before merging. Use this when you believe your feature/bugfix is ready.

### Pre-Merge Checklist

#### 1. Code Quality Verification

**Run All Tests**
```bash
# Verify all tests pass
npm test          # JavaScript/Node
pytest            # Python
go test ./...     # Go
cargo test        # Rust
```

**Run Linters**
```bash
# Check code style and quality
npm run lint      # JavaScript
flake8 .          # Python
golangci-lint run # Go
cargo clippy      # Rust
```

**Run Type Checker** (if applicable)
```bash
npm run type-check    # TypeScript
mypy .                # Python
```

**Run Build**
```bash
# Ensure project builds successfully
npm run build
go build
cargo build
```

#### 2. Code Review Self-Check

Before requesting review, review your own changes:

**Check the Diff**
```bash
git diff main...HEAD
# or
git diff origin/main...HEAD
```

**Questions to Ask:**
- Are all changes intentional and necessary?
- Did I accidentally commit debugging code or console.logs?
- Are there commented-out code blocks that should be removed?
- Are variable/function names clear and descriptive?
- Is the code well-structured and readable?
- Did I add adequate comments for complex logic?

#### 3. Documentation Updates

**Update Documentation if Needed:**
- [ ] README.md reflects new features or changes
- [ ] API documentation is updated
- [ ] CHANGELOG.md has an entry for this change
- [ ] Inline code comments explain complex logic
- [ ] Function/class docstrings are complete

**Example CHANGELOG Entry:**
```markdown
## [Unreleased]
### Added
- User authentication with JWT tokens
- Password reset functionality

### Fixed
- Bug where form validation failed on special characters

### Changed
- Updated database schema for user profiles
```

#### 4. Testing Coverage

**Verify Test Coverage:**
- [ ] New features have corresponding tests
- [ ] Bug fixes include regression tests
- [ ] Edge cases are covered
- [ ] Integration tests pass (if applicable)
- [ ] Manual testing completed for UI changes

**Run Coverage Report:**
```bash
npm run test:coverage
pytest --cov
go test -cover ./...
```

#### 5. Dependency Management

**Check Dependencies:**
- [ ] No unnecessary dependencies added
- [ ] New dependencies are documented/justified
- [ ] Dependencies are pinned to specific versions
- [ ] No security vulnerabilities in dependencies

```bash
npm audit          # JavaScript
pip-audit          # Python
cargo audit        # Rust
```

#### 6. Git Housekeeping

**Clean Up Commits:**

Consider squashing or organizing commits:
```bash
# Interactive rebase to clean up commits
git rebase -i origin/main

# Squash multiple commits into one
git rebase -i HEAD~3
```

**Good Commit Message:**
- Clear and descriptive
- Explains "why" not just "what"
- References issue/ticket number if applicable

```
Fix form validation to allow special characters (#123)

The previous regex pattern rejected valid special characters
in user input. Updated the pattern to allow common special
chars while still preventing injection attacks.

Fixes #123
```

#### 7. Sync with Main Branch

**Update from Main:**
```bash
# Ensure your branch is up to date
git fetch origin
git rebase origin/main

# Or merge if preferred
git merge origin/main
```

**Resolve Conflicts:**
- Carefully review and test conflict resolutions
- Run tests after resolving conflicts

#### 8. Final Verification

**One Last Check:**
```bash
# Clean build from scratch
rm -rf node_modules && npm install
# or
rm -rf target && cargo build
# or
go clean && go build

# Run full test suite
npm test
```

#### 9. Create Pull Request

**PR Title:**
- Concise and descriptive
- Include ticket/issue number if applicable

**PR Description Should Include:**
```markdown
## Summary
Brief description of what this PR does

## Changes
- Added user authentication
- Implemented password reset flow
- Updated user profile schema

## Testing
- All unit tests pass
- Manual testing completed on Chrome, Firefox, Safari
- Tested password reset flow end-to-end

## Screenshots (if UI changes)
[Include relevant screenshots]

## Related Issues
Closes #123
Related to #456

## Checklist
- [x] Tests added/updated
- [x] Documentation updated
- [x] No breaking changes
- [x] Backward compatible
```

**Request Reviewers:**
- Tag appropriate team members
- Add labels (feature, bugfix, etc.)
- Assign to project/milestone if applicable

#### 10. Post-PR Tasks

**After Creating PR:**
- [ ] Monitor CI/CD pipeline status
- [ ] Address any CI failures immediately
- [ ] Respond to review comments promptly
- [ ] Make requested changes in new commits (easier for reviewers)
- [ ] Re-request review after addressing feedback

## Decision Flow

When you invoke this skill, follow this flow:

1. **Are all tests passing?**
   - No → Fix failing tests first
   - Yes → Continue

2. **Is the build successful?**
   - No → Fix build errors
   - Yes → Continue

3. **Is documentation updated?**
   - No → Update documentation
   - Yes → Continue

4. **Are commits clean and well-organized?**
   - No → Clean up with interactive rebase
   - Yes → Continue

5. **Is branch synced with main?**
   - No → Rebase or merge from main
   - Yes → Continue

6. **Ready to create PR?**
   - Yes → Create detailed PR
   - No → Address remaining issues

## Examples

### Example 1: Feature Complete

```
User: "I've finished implementing the user auth feature"

Checklist:
✓ All tests passing (15/15)
✓ Linter clean (no warnings)
✓ Build successful
✓ README updated with auth setup instructions
✓ Added tests for login, logout, token refresh
✓ No new security vulnerabilities
✓ Commits squashed into 3 logical commits
✓ Rebased on latest main
✓ Manual testing complete

→ Ready to create PR
```

### Example 2: Bug Fix

```
User: "Fixed the form validation bug"

Checklist:
✓ Test added to reproduce original bug
✓ Test now passes with fix
✓ All other tests still passing
✓ Linter clean
✗ CHANGELOG not updated

→ Update CHANGELOG, then create PR
```

### Example 3: Not Ready

```
User: "Is this branch ready?"

Checklist:
✓ Code written
✗ 2 tests failing
✗ Linter showing 5 errors
✗ Build fails in production mode
✗ No documentation

→ Not ready. Fix tests, linter errors, and build first.
```

## When to Use This Skill

- About to create a pull request
- User asks "is this ready to merge?"
- Completing a feature branch
- Finishing a bug fix
- Before requesting code review
- When unsure if work is complete

## Best Practices

### Commit Organization
- **One feature = One PR**: Keep PRs focused
- **Atomic commits**: Each commit should be a logical unit
- **No WIP commits**: Clean these up before PR

### Testing
- **Test locally first**: Don't rely on CI to catch basic issues
- **Test edge cases**: Not just happy path
- **Regression tests**: For bug fixes

### Communication
- **Clear PR description**: Help reviewers understand context
- **Link related issues**: Create traceability
- **Explain trade-offs**: If you made debatable decisions, explain why

### Timing
- **Don't rush**: A few extra minutes of checking saves review cycles
- **But don't overthink**: Perfect is the enemy of done
- **Respond quickly**: Address review feedback promptly
