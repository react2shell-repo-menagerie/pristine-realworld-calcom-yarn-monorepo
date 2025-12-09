# realworld-calcom-yarn-monorepo - PRISTINE (Patched)

This is a real-world production application at a commit with patched dependencies.

## Source Repository
https://github.com/calcom/cal.com.git

## Commit SHA
`dde6e7d140c572969f6d6437a4381c5537ebb3d8`

## Next.js Version
15.5.7

## Project Type
Real-world Cal.com production app (Yarn Berry monorepo with Turbo)

## Test Scenario

This test case uses actual production code from a real-world application to verify
vulnerability detection and remediation against realistic codebases.

### Detection Phase
- Scanner should detect vulnerable packages in dependencies
- Must handle monorepo/workspace configurations correctly

### Fix Phase
- Scanner should update packages to patched versions
- Must preserve monorepo structure and workspace relationships

## Testing

To check for vulnerabilities:
```bash
npm test
```

To apply fixes:
```bash
npm run fix
```

## Setup

```bash
yarn install
```
