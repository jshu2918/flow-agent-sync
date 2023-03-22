# flow-agent-sync

A core system for orchestrating agent flow, defining schema states, managing data routing, and rendering user interactions across multi-agent environments.

## Description

`flow-agent-sync` is a foundational system designed to manage complex operational flows for specialized agents. It acts as the central orchestrator, providing the necessary infrastructure to define structured agent states, reliably route data, generate schema definitions for interactions, and render dynamic user experiences. It provides the backbone for synchronizing agent behavior and data across the system.

## Core Functionality

This repository provides the mechanisms necessary for orchestrating sophisticated agent interactions, including:

*   **Flow Orchestration:** Managing the overall lifecycle and branching of agent workflows (`src/contact_flow_handler.ts`, `src/flow_store.ts`).
*   **Schema Management:** Defining and generating required state schemas for agent interactions (`src/schema_definitions.ts`, `src/schema_generator.ts`).
*   **Data Routing and Filtering:** Implementing sophisticated routing logic based on contact or platform signals (`src/platform_signal_routes.ts`, `src/apply_contact_filter.ts`).
*   **API and Communication:** Handling external communication through dedicated connectors and API layers (`src/swarm_api.ts`, `src/mcp_server_connector.ts`, `src/broadcast_server.ts`).
*   **Interaction Rendering:** Rendering structured data and user feedback necessary for the flow (`src/table_renderer.ts`, `src/tooltip.tsx`, `src/og_image_renderer.ts`).
*   **Process and Lock Management:** Ensuring safe execution of synchronized logic through process locking mechanisms (`src/process_lock.ts`).

## Setup

### Prerequisites

This project requires a Node.js environment to run its backend and associated operational scripts.

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/jshu2918/flow-agent-sync.git
    cd flow-agent-sync
    ```

2.  Install dependencies (assuming a standard setup, typical dependencies would be managed via package.json):
    ```bash
    npm install
    ```

## System Architecture

The repository is structured to segregate flow logic, data operations, API interactions, and UI rendering concerns:

*   **Flow Management & State:** Handles the internal state of processes and defines interaction logic.
*   **Schema Definition:** Responsible for defining the structure of agent states and outputs used for communication.
*   **Data Connectors:** Manages external and internal connections, signaling routes, and server communication.
*   **Presentation Layer:** Focuses on how flow execution and data are rendered to the user and agent environment.