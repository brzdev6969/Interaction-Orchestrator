# Interaction-Orchestrator

A cohesive system for managing complex workflow execution, real-time context state, and multi-agent interaction capabilities.

The Interaction-Orchestrator provides a robust framework for managing sophisticated, cross-system operations. It integrates workflow execution, real-time context state management, and facilitates complex interactions between various agents, delivered via a powerful orchestration layer.

## ✨ Features

*   **Complex Workflow Execution:** Manage intricate, multi-step workflows through an orchestrator system (defined via Terraform and internal core modules).
*   **Multi-Agent Interaction:** Seamlessly handle communication and request routing for multiple AI agents, allowing for controlled decision-making and execution.
*   **Real-Time Context State:** Maintain accurate, real-time state of the current operation and interaction sessions using dedicated context state modules.
*   **API Command System:** Exposed command endpoints for specific actions (e.g., deleting email routing rules, agent requests, and contact actions).
*   **Network Security:** Implement essential network protection measures, such as SSRF (Server-Side Request Forgery) protection.
*   **Frontend Interaction:** Provide an interactive user interface for managing data, visualizing timelines (via calendar integration), and handling large-scale selections.
*   **Modular Core:** A structured internal architecture handling message processing, file context management, and core utilities.

## 🚀 Getting Started

Since this repository involves diverse components, setup involves establishing dependencies for both backend execution and frontend display.

### Prerequisites

*   Node.js/npm environment
*   Terraform (for infrastructure-as-code definitions)

### Installation

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/brzdev6969/Interaction-Orchestrator.git
    cd Interaction-Orchestrator
    ```

2.  **Install Dependencies:**
    Install necessary dependencies based on configuration files (e.g., `package.json` or other dependency manifests):
    ```bash
    npm install
    ```

3.  **Setup Infrastructure (Optional):**
    If deploying the system involves cloud resources, configure the environment variables and apply infrastructure definitions:
    ```bash
    # Ensure your necessary environment variables are set
    export INTERACTION_ORCHESTRATOR_CONFIG="..."

    # Apply Terraform configuration (if applicable)
    terraform init
    terraform apply
    ```

## 📚 Architecture Overview

The application is built upon a tripartite architecture:

*   **Orchestration Core:** Contains the central logic governing workflow management, context handling (`src/core`), and routing logic.
*   **Agent & API Layer:** Defines the interfaces for multi-agent requests, specific backend actions, and core communication interfaces (`src/api`).
*   **Interaction Layer:** Manages the presentation, state tracking, and real-time input/output, heavily utilizing TypeScript for frontend components (`.tsx`) and utility functions (`src/utils`).

## 💡 Usage Examples

### Initiating an Agent Request
Requests are handled through the agent request mechanism, structured by relevant arguments:
- Refer to: `src/api/ai_agent_request.ts`

### Running a Workflow
Workflow execution logic is defined and managed through the base definitions:
- Refer to: `main.tf` and internal Orchestration definitions.

### Real-Time State Management
The system maintains a synchronized state crucial for multi-agent coordination and viewing:
- Refer to: `chat_pane_state.ts` and context management functions in `src/core/file_context_manager.ts`.