# algorithm-mapper

Dynamic rule routing and iteration engine for complex transformations and logical evaluation across data pipelines.

`algorithm-mapper` is a sophisticated engine designed to handle complex logical routing, dynamic iteration, and data transformations necessary for evaluating and manipulating data across various processing stages. It functions as a centralized system for managing "rules" and dispatching flows within data pipelines.

## ✨ Features

*   **Dynamic Routing Engine:** Core logic for dynamically routing data streams based on defined rules and triggers.
*   **Complex Transformations:** Supports sophisticated operations to modify and project data within the pipeline.
*   **Rule Management:** Components for merging and defining logical rules across entities.
*   **Data Handling Utilities:** Includes utilities for safe regular expression processing, utility functions, data encoding (e.g., UTF32 codec), and binary manipulation.
*   **API Integration:** Provides specific services for API calls and detailed execution logging.
*   **Comprehensive Testing:** Extensive suite of unit and benchmark tests ensuring reliability of all core algorithmic logic.
*   **Infrastructure Definition:** Utilizes Terraform for defining and managing the necessary infrastructure.

## 🚀 Getting Started

Since this repository deals with data processing pipelines and application logic, setup primarily involves setting up the required environment via Terraform and running the tests to validate the core engine.

### Prerequisites

*   Node.js environment
*   Terraform installed
*   npm/yarn for running tests

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/rfergy191/algorithm-mapper.git
    cd algorithm-mapper
    ```

2.  **Setup Environment (Requires external configuration):**
    Use Terraform to provision the necessary infrastructure defined in the project. (Details typically specified in infrastructure configuration files.)
    ```bash
    terraform init
    # Apply appropriate plan/apply commands for infrastructure.tf
    ```

3.  **Run Tests:**
    Execute the benchmark and specific test suites to verify the algorithmic core and utility functions.
    ```bash
    npm test
    # Or run specific test targets:
    node tests/benchmark.js
    node tests/findmyway_test.js
    ```

## 🗂️ Project Structure

The repository is structured to separate data transformation logic, core systems, utility functions, and testing infrastructure:

*   **`src/`**: Contains the core application logic and services.
    *   `src/core/`: Core components handling routing (`triggers_router.js`) and rule definition (`language_definition.js`, `rule_merger.js`).
    *   `src/api/`: Endpoints and data handling interactions (`ajv_provider.js`, `api_call_logger.js`).
    *   `src/projection_transform.js`: Logic for complex data reshaping.
    *   `src/utils/`: Helper modules for various operational tasks (`safe-regex2.js`, `utf32_codec.js`, `utility_functions.js`, `binary_copy.js`).
*   **`tests/`**: Houses comprehensive tests for functionality validation.
*   **`infrastructure.tf`**: Configuration files for deploying the platform resources using Terraform.

## 📚 Usage

The system relies on defining logical routing rules (within `src/core/`) and leveraging transformation functions (within `src/`) connected by robust middleware and utilities.

1.  **Define Rules:** Configure the system with the appropriate routing definitions (defined via the core language).
2.  **Configure Infrastructure:** Utilize `infrastructure.tf` to deploy the required cloud/system resources.
3.  **Execute Pipeline:** Utilize the router to dynamically route data based on incoming triggers.
4.  **Transform Data:** Apply transformation functions for complex output projections.
5.  **Verify:** Rely on the detailed test suite (`tests/*.js`) and benchmarking tools to ensure the integrity and performance of the algorithm evaluation.