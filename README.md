# execution-fabric

A comprehensive framework for defining, routing, and executing structured agent tasks using real-time schema validation and dynamic state management.

`execution-fabric` is a highly modular system designed to manage complex agent workflow execution. It provides the necessary components for defining operational schemas, intelligently routing tasks, dynamically managing state across execution phases, and ensuring real-time validation of inputs against predefined structures. It serves as the foundational layer for building sophisticated, reliable, and auditable agent systems.

## Features

*   **Structured Task Definition:** Define complex agent behaviors and tasks using real-time schema validation to ensure data integrity before execution.
*   **Dynamic State Management:** Automatically manage and track the evolving state of long-running agent operations, allowing for robust continuation and tracking.
*   **Intelligent Routing:** Implement sophisticated routing mechanisms to direct tasks to the appropriate execution pathways based on context and prerequisites.
*   **Schema and Grammar Engine:** Incorporate systems for defining data models and execution logic using grammar parsing, enabling precise control over task flows.
*   **Modular Execution:** Integrate various execution methods, including shell runners, specialized data analysis, and API calls, allowing for versatile task operations (e.g., YARA scanning, SQL storage interaction, and complex aggregation).
*   **Dynamic Agent Memory:** Provide advanced tools for storing and retrieving complex agent memory and context, essential for handling extended stateful interactions.
*   **Real-time Validation:** Ensure all incoming data and state transitions comply with defined schema rules, dramatically increasing execution predictability and reliability.
*   **Extensibility:** Designed as a cohesive fabric, allowing users to hook into various functional components (e.g., custom schedulers, data exporters, UI interfaces) seamlessly.

## Architecture

The framework is structured into core modules for definition, routing, execution, and state management. Key functionalities managed by `execution-fabric` include:

1.  **Schema Layer:** Handles the real-time definition, parsing, and validation of task inputs (via `schema_parser.rs` and related components).
2.  **Routing and Orchestration:** Determines the optimal path for an executed task by leveraging grammar logic, state history, and context analysis.
3.  **State Manager:** Manages the persistent state of agents and tasks using dynamic state structures (`destatis_data.json`, `src/data.rs`).
4.  **Execution Plane:** Provides various execution endpoints, integrating specialized runners (`shell_runner.rs`, `api_execution.rs`) and operational processors (e.g., `yara_scanner_worker.rs`, `parquet_exporter.rs`).
5.  **Instrumentation:** Includes monitoring and feedback mechanisms, such as gauge visualization, PromQL parsing, and specialized reporting for build and routing events.

## Setup and Installation

This framework is written primarily in Rust and relies on integrated component libraries for defining agent logic and interaction protocols.

### Prerequisites

*   Rust toolchain (must be installed with appropriate target support)

### Installation

Clone the repository and build the project:

```bash
git clone https://github.com/hkimmy498/execution-fabric.git
cd execution-fabric
cargo build --release
```

### Running the Execution Fabric

Execute the compiled binary using the generated test and execution protocols (details available in related test files like `src/routing_tests.rs`).

For comprehensive instruction on defining agent schemas and starting the execution environment, refer to the specific configuration files and examples within the source structure.