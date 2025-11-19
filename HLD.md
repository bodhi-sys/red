# High-Level Design (HLD) for "red"

## 1. Introduction

### 1.1 Purpose

This document provides a high-level overview of the system architecture and design for "red," a modern `ed` clone. It builds upon the requirements outlined in the `SRS.md` and defines the core components, their interactions, and the development methodologies that will guide implementation.

### 1.2 Scope

This HLD covers the architectural design, component breakdown, data flow, and technology stack for "red." It is intended for the development team to ensure a cohesive, maintainable, and extensible system.

## 2. Architectural Goals

The architecture of "red" is designed to achieve the following goals:

-   **Declarative and Functional**: The core logic will be designed in a declarative style, emphasizing pure functions and immutable data structures where possible. This leads to a more predictable and testable codebase.
-   **Modularity and Extensibility**: The system will be composed of loosely coupled modules, allowing for independent development, testing, and extension (e.g., adding new autocompletion sources or addressable text objects).
-   **Performance**: The design will prioritize performance, ensuring the editor is fast and responsive, even with large files.
-   **Testability**: The architecture is designed from the ground up to be easily testable, facilitated by the TDD and BDD methodologies.

## 3. Development Methodology

"red" will be developed using a combination of a declarative architectural approach, Test-Driven Development (TDD), and Behavior-Driven Development (BDD).

### 3.1 Declarative Approach

The editor's architecture will be heavily influenced by declarative patterns, similar to those found in frameworks like Elm or Redux. The core of the application will be a state machine where:

-   The entire state of the editor (text buffer, cursor, command history, UI state) is held in a single, well-defined data structure (the `Model`).
-   User input and other events are represented as messages.
-   An `update` function, which is a pure function, takes the current state and a message and produces a new state. `(State, Message) -> NewState`.
-   A `view` function takes the current state and renders it to the terminal.

This unidirectional data flow makes the application's logic easy to reason about, debug, and test.

### 3.2 Test-Driven Development (TDD)

TDD will be the primary methodology for developing individual components. The workflow will follow the classic "Red-Green-Refactor" cycle:

1.  **Red**: Write a failing unit test that defines a new feature or function.
2.  **Green**: Write the minimum amount of code required to make the test pass.
3.  **Refactor**: Clean up and optimize the code while ensuring the tests still pass.

Every component, from the command parser to the text buffer manipulation logic, will be developed with a comprehensive suite of unit tests.

### 3.3 Behavior-Driven Development (BDD)

BDD will be used to guide the development of features from a user's perspective and to drive integration and end-to-end testing.

-   **Scenarios**: Features described in the `SRS.md` will be translated into concrete scenarios written in a Gherkin-like syntax (Given/When/Then).
-   **Example Scenario**:
    ```gherkin
    Feature: Substitute command
      Scenario: User substitutes the first occurrence of a word on a line
        Given a file with the content "hello world world"
        And the cursor is on line 1
        When the user enters the command "s/world/rust/"
        Then the line content should be "hello rust world"
    ```
-   These scenarios will be implemented as automated end-to-end tests that drive the application as a user would.

## 4. High-Level Architecture

The architecture of "red" will follow a modular, message-passing design inspired by the Model-View-Update (MVU) pattern.

```
+-----------------+      +----------------+      +---------------+
|   User Input    |----->| Command Parser |----->| Core Engine   |
+-----------------+      +----------------+      | (Update Logic)|
        ^                      |               +---------------+
        |                      |                       |
        |                      | (Invalid Command)     | (State Change)
        |                      |                       |
+-----------------+      +-----v----------+      +-----v---------+
| Rendering Engine|<-----|   View Logic   |<-----|  Editor State |
| (TUI)           |      +----------------+      |  (Model)      |
+-----------------+                              +---------------+
```

### 4.1 Component Breakdown

The system will be broken down into the following key components:

-   **Core Engine**: The heart of the editor. It will contain the `update` logic and manage the editor's state (`Model`). This component is responsible for applying commands and managing the text buffer, undo/redo history, and other core data.
-   **Command Parser**: A pure function that takes a raw string from the user and attempts to parse it into a structured `Command` message that the Core Engine can understand.
-   **Editor State (`Model`)**: A central struct that holds the entire state of the application. This includes:
    -   The text buffer (likely implemented with a Rope data structure for efficiency).
    -   Cursor position and selection state.
    -   Command history.
    -   The current mode of the editor.
-   **Addressing & Selection Module**: A library of functions responsible for resolving `addr` expressions into concrete line/character selections within the text buffer. This module will be designed to be highly extensible.
-   **Rendering Engine (TUI)**: The `view` logic. This component is responsible for taking the `Editor State` and rendering it to the terminal. It will manage the TUI, handle syntax highlighting, and display autocompletion menus.
-   **Autocompletion Engine**: A pluggable module that receives the current editor state and provides completion suggestions from various sources (LSP, buffer keywords, commands, user-defined lists).
-   **Macro & Scripting Engine**: An engine responsible for executing user-defined macros and functions, which are essentially sequences of commands.
-   **LSP Client**: A dedicated module for managing communication with external Language Server Protocol processes.

### 4.2 Data Flow

1.  The `Rendering Engine` captures user input (e.g., a keystroke).
2.  The input is passed to the `Command Parser`.
3.  If the input forms a complete command, the parser produces a `Command` message.
4.  The `Command` message is sent to the `Core Engine`.
5.  The `Core Engine`'s `update` function takes the current `Editor State` and the `Command` and produces a *new* `Editor State`.
6.  The new `Editor State` is passed to the `Rendering Engine`, which updates the display on the screen.
7.  The loop repeats.

## 5. Technology Stack

-   **Language**: Rust (stable toolchain).
-   **TUI Management**: `crossterm` or `termion` for cross-platform terminal manipulation.
-   **Text Buffer**: `ropey` or a similar Rope data structure crate for efficient handling of large text files.
-   **Syntax Highlighting**: A library like `syntect` for powerful, Sublime Text-compatible syntax highlighting.
-   **LSP Client**: `tower-lsp` or a custom implementation for LSP communication.
-   **Testing**:
    -   Unit/Integration Testing: Rust's built-in testing framework.
    -   BDD/E2E Testing: A crate like `cucumber` or a custom test runner to execute Gherkin-style feature files.
