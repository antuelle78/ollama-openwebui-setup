# Agent Guidelines

## Commands
- **Build**: `npm run build` or `yarn build`
- **Lint**: `npm run lint` or `yarn lint`
- **Test all**: `npm test` or `yarn test`
- **Test single**: `npm test -- --testNamePattern="test name"` or `yarn test --testNamePattern="test name"`
- **Type check**: `npm run typecheck` or `tsc --noEmit`

## Code Style
- **Imports**: Group imports (external libs, then internal modules). Use absolute imports for internal modules
- **Formatting**: Use Prettier with 2-space indentation, single quotes, semicolons
- **Types**: Use TypeScript with strict mode. Define interfaces for objects, use union types for variants
- **Naming**: camelCase for variables/functions, PascalCase for classes/components, UPPER_SNAKE for constants
- **Error handling**: Use try/catch for async operations, throw descriptive Error objects, handle edge cases
- **Components**: Functional components with hooks, prop destructuring, early returns for conditionals
- **State**: Use useState for local state, useContext for global state, avoid prop drilling
- **Testing**: Unit tests for utilities, integration tests for components, mock external dependencies

## Commit Guidelines
- Use conventional commits: `feat:`, `fix:`, `docs:`, `refactor:`, `test:`
- Keep commits focused and atomic
- Write clear commit messages explaining the why, not just the what