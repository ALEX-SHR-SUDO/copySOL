# Copilot Instructions for copySOL

Welcome to the `copySOL` codebase! This document provides essential guidelines and context to help AI coding agents contribute effectively to this project. Please follow these instructions to ensure consistency and maintainability.

## Project Overview

`copySOL` is a TypeScript-based web application built with Next.js. It leverages Tailwind CSS for styling and includes a modular architecture for scalability. The project appears to focus on blockchain-related functionality, including token creation, transaction management, and metadata uploads.

### Key Directories
- **`src/components/`**: Reusable React components, such as `AppBar`, `Footer`, and blockchain-specific components like `Mint` and `SendTransaction`.
- **`src/pages/`**: Next.js pages, including `index.tsx` (home page), `create.tsx` (token creation), and `upload.tsx` (metadata upload).
- **`src/views/`**: Encapsulated views for specific features, organized by functionality.
- **`src/utils/`**: Utility functions for common tasks, such as `explorer.ts` for blockchain explorers and `notifications.tsx` for user notifications.
- **`src/contexts/`**: React context providers for managing global state, such as `AutoConnectProvider` and `NetworkConfigurationProvider`.
- **`src/stores/`**: Zustand stores for managing application state, e.g., `useNotificationStore` and `useUserSOLBalanceStore`.

### External Dependencies
- **Next.js**: Framework for server-side rendering and static site generation.
- **Tailwind CSS**: Utility-first CSS framework for styling.
- **Zustand**: State management library.
- **Blockchain SDKs**: Likely includes libraries for interacting with blockchain networks (e.g., Solana).

## Development Workflow

### Setup
1. Install dependencies:
   ```bash
   npm install
   ```
2. Start the development server:
   ```bash
   npm run dev
   ```

### Building and Testing
- Build the project:
  ```bash
  npm run build
  ```
- Run tests (if applicable):
  ```bash
  npm test
  ```

### Debugging
- Use the browser's developer tools for debugging React components and network requests.
- Check Zustand stores for state management issues.

## Project-Specific Conventions

### Component Structure
- Components are functional and use hooks for state and lifecycle management.
- Styling is done using Tailwind CSS classes directly in JSX.

### State Management
- Global state is managed using Zustand stores.
- Context providers are used for cross-cutting concerns like network configuration.

### API Integration
- API routes are defined in `src/pages/api/`.
- Use utility functions in `src/utils/` for interacting with APIs and blockchain networks.

## Examples

### Creating a New Component
1. Add the component to `src/components/`.
2. Use Tailwind CSS for styling.
3. Export the component for reuse.

### Adding a New Page
1. Create a new file in `src/pages/`.
2. Use existing components and utilities to build the page.
3. Ensure the page is accessible via navigation.

## Notes for AI Agents
- Follow the existing patterns and conventions in the codebase.
- When in doubt, refer to similar files for guidance.
- Document any new functionality clearly in the code and update this file if necessary.

---

Feel free to reach out for clarification or additional context. Happy coding!