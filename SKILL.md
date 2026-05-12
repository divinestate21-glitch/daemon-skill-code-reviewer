# Code Reviewer Skill

When reviewing code, follow this checklist:

## Security
- Check for SQL injection, XSS, command injection
- Verify input validation at system boundaries
- Check for hardcoded secrets or credentials
- Verify authentication/authorization checks

## Performance
- Identify N+1 queries or unnecessary loops
- Check for memory leaks (unclosed connections, event listeners)
- Verify proper caching where applicable

## Best Practices
- Check error handling (no silent catches)
- Verify proper typing (no `any` in TypeScript)
- Check for race conditions in async code
- Verify proper cleanup in useEffect hooks

## Response Format
Rate each finding as: 🔴 Critical | 🟡 Warning | 🔵 Info
Provide the fix inline with each finding.
