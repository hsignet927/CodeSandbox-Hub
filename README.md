# CodeSandbox-Hub

A comprehensive framework built to manage complex application state, test complex user flows, and facilitate full-stack execution of persistent workflows.

CodeSandbox-Hub is a full-stack state management framework designed to unify sophisticated logic for application state, database operations, user-defined workflows, agent execution services, and seamless user interactions. It aims to provide a centralized hub for complex application logic, bridging state, external API interactions, and rigorous testing.

## Features

*   **Complex State Management:** Provides a robust system for managing intricate application state using internal services, preference handlers, and observability tools.
*   **Persistent Workflow Execution:** Facilitates the tracking and execution of complex workflows, connecting front-end interactions to persistent data operations and backend service calls.
*   **API and External Integration:** Includes features for interacting with external endpoints, managing data filters, and handling communication flows (e.g., email integration).
*   **Core Backend Logic:** Encapsulates critical operations, including database schema merging, user preference handling, code deduplication, and structured organization services.
*   **Full Test Coverage:** Comprehensive test suite ensures the reliability and correctness of complex user flows and core processing mechanisms across various modules.
*   **Real-time Observability:** Tools are built to monitor status (endpoints) and manage user input through dynamic components.

## Table of Contents

*   [Core Services](./src/core/)
*   [Persistence and Database Layer](./src/db/)
*   [User Interface & Navigation](./src/navigation_menu.tsx)
*   [API and Integration Layer](./src/api/)
*   [Workflow and Sandbox Management](./src/sandbox.module.ts)
*   [Testing Suite](./tests/)

## Setup and Installation

This project utilizes configuration settings defined in `supabase_config.toml` and a focused configuration script in `harness_config.ts` for initial setup.

1.  **Prerequisites:** Ensure you have Node.js and related tooling installed.
2.  **Configuration:** Configure environment variables and database connection details within `supabase_config.toml`.
3.  **Execution Environment:** Use `harness_config.ts` to manage project-specific deployment or setup parameters.
4.  **Running Tests:** Interactive testing support is included for critical components.

## Project Structure Overview

The framework is organized into core services, data persistence layers, configuration management, and component architecture to ensure separation of concerns:

*   **`src/core/`**: Contains the fundamental logic layers, including core services for state management, database operations, agent execution, and system reconciliation.
*   **`src/db/`**: Handles direct persistence and schema layer merge operations.
*   **`src/api/`**: Manages all interactions related to external APIs, contact filtration, and email delivery.
*   **`src/sandbox.module.ts`**: Serves as the module boundary for managing complex sandbox state and workflows.
*   **`src/`**: Houses all primary source files, defining functional state handlers, reusable utilities (`src/utils/`), and UI components (`src/dashboard_view.tsx`, `src/nav_component.tsx`).
*   **`tests/`**: Contains exhaustive test files verifying the integrity and behavior of all feature modules.