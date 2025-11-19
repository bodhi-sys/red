# Low-Level Design (LLD) for "red"

## 1. Introduction

### 1.1 Purpose

This document provides a low-level design for the "red" editor, breaking down the components defined in the `HLD.md` into concrete data structures, function signatures, and module interactions. It serves as a detailed blueprint for implementation, guiding developers in writing clean, testable, and maintainable code that adheres to the project's architectural principles.

## 2. Core Data Structures (`src/state.rs`)

The entire state of the application will be encapsulated within a central `EditorState` struct. This design is central to our declarative approach, ensuring that the application's state is predictable and easy to manage.

```rust
// Using the ropey crate for efficient text manipulation
use ropey::Rope;

/// Represents the entire state of the editor at any given moment.
pub struct EditorState {
    /// The text content of the file being edited.
    pub buffer: Rope,
    /// The current line number (1-indexed).
    pub current_line: usize,
    /// The path to the file on disk, if it exists.
    pub file_path: Option<String>,
    /// A stack for undo operations, storing previous states.
    pub undo_stack: Vec<EditorState>,
    /// A stack for redo operations.
    pub redo_stack: Vec<EditorState>,
    /// The content of the command line buffer.
    pub command_buffer: String,
    /// The last error message, if any.
    pub last_error: Option<String>,
    /// A flag indicating whether the editor should quit.
    pub should_quit: bool,
}

/// Represents a parsed user command. This enum is the primary input to the `update` function.
#[derive(Debug, PartialEq)]
pub enum Command {
    // Editing Commands
    Append(Vec<String>),
    Change { range: AddressRange, lines: Vec<String> },
    Delete(AddressRange),
    Insert { before_line: usize, lines: Vec<String> },
    Substitute { range: AddressRange, from: String, to: String, global: bool },

    // Navigation and Display Commands
    Print { range: AddressRange, numbered: bool },
    GoToLine(usize),
    PrintLineNumber(Option<usize>),

    // File I/O
    Write(Option<String>),
    Quit,

    // Meta Commands
    Undo,
    Redo,
    Help,
}

/// Represents a single address or a range of addresses.
#[derive(Debug, PartialEq, Clone)]
pub struct AddressRange {
    pub start: Address,
    pub end: Address,
}

/// Defines how a single line address is specified by the user.
#[derive(Debug, PartialEq, Clone)]
pub enum Address {
    Line(usize),
    CurrentLine,
    LastLine,
    Pattern(String),
}
```

## 3. Component Design & APIs

### 3.1 Command Parser (`src/parser.rs`)

The parser is a pure function responsible for converting user input strings into structured `Command` enums. It will be developed using TDD.

**Public API:**
```rust
/// Parses a raw string command into a Command enum.
/// This is a pure function with no side effects.
pub fn parse_command(input: &str) -> Result<Command, ParseError> {
    // Implementation will use string splitting and regex to match command patterns.
    // Each command (a, c, d, s, g, etc.) will have its own parsing logic.
    unimplemented!()
}

#[derive(Debug, PartialEq)]
pub struct ParseError(String);
```

**TDD Example (`src/parser.rs`):**
```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_parse_simple_substitute() {
        let input = "s/foo/bar/";
        let expected = Ok(Command::Substitute {
            range: AddressRange { start: Address::CurrentLine, end: Address::CurrentLine },
            from: "foo".to_string(),
            to: "bar".to_string(),
            global: false,
        });
        assert_eq!(parse_command(input), expected);
    }

    #[test]
    fn test_parse_global_substitute_with_range() {
        let input = "1,$s/hello/world/g";
        let expected = Ok(Command::Substitute {
            range: AddressRange { start: Address::Line(1), end: Address::LastLine },
            from: "hello".to_string(),
            to: "world".to_string(),
            global: true,
        });
        assert_eq!(parse_command(input), expected);
    }
}
```

### 3.2 Core Engine (`src/editor.rs`)

The Core Engine contains the primary `update` function, which is the heart of the declarative architecture.

**Public API:**
```rust
use crate::state::{EditorState, Command};

/// The core update function. It takes the current state and a command,
/// and returns the new state. This function is pure and has no side effects.
pub fn update(mut state: EditorState, command: Command) -> EditorState {
    // A large match statement will handle each Command variant.
    match command {
        Command::Append(lines) => {
            // Logic to append lines to the buffer.
            // A snapshot of the state before modification is pushed to the undo stack.
        }
        Command::Delete(range) => {
            // Logic to resolve the address range and delete lines.
        }
        Command::Substitute { range, from, to, global } => {
            // Logic for substitution.
        }
        // ... other command handlers
        _ => unimplemented!(),
    }
    // Return the modified state.
    state
}
```

### 3.3 Rendering Engine (`src/view.rs`)

The Rendering Engine is responsible for displaying the `EditorState` to the user in the terminal.

**Public API:**
```rust
use crate::state::EditorState;
use crossterm::terminal; // Example TUI library

/// Renders the entire TUI based on the current EditorState.
/// This function is responsible for all screen drawing.
pub fn view(state: &EditorState, terminal: &mut impl std::io::Write) {
    // 1. Clear the screen.
    // 2. Render the file content (the buffer). This is where syntax highlighting will be applied.
    // 3. Render the status line/command line at the bottom.
    // 4. Render any error messages from `state.last_error`.
    // 5. Position the cursor.
    // 6. Flush the terminal buffer.
    unimplemented!()
}
```

## 4. BDD and End-to-End Testing

BDD scenarios will be implemented as end-to-end tests that simulate user interaction and verify the resulting state. These tests will drive the application through the `main` loop, providing input and asserting on the final `EditorState` or the terminal output.

**Example BDD Test (`tests/bdd.rs`):**

```rust
// This is a conceptual example of a BDD test runner.

#[test]
fn scenario_substitute_word() {
    // GIVEN: A file with the content "hello world world"
    let initial_state = EditorState {
        buffer: Rope::from_str("hello world world\n"),
        current_line: 1,
        // ... other initial fields
    };

    // WHEN: The user enters the command "s/world/rust/"
    let command = parse_command("s/world/rust/").unwrap();
    let final_state = update(initial_state, command);

    // THEN: The line content should be "hello rust world"
    let expected_buffer = Rope::from_str("hello rust world\n");
    assert_eq!(final_state.buffer, expected_buffer);
}
```

## 5. Directory Structure

The project will be organized into modules that align with the component design.

```
red/
├── src/
│   ├── main.rs         # Main application loop, ties everything together
│   ├── state.rs        # Core data structures (EditorState, Command, etc.)
│   ├── parser.rs       # Command parsing logic
│   ├── editor.rs       # Core update function
│   ├── view.rs         # Rendering and TUI logic
│   └── modules/
│       ├── addressing.rs # Address resolution logic
│       └── highlighting.rs # Syntax highlighting logic
├── tests/
│   └── bdd.rs          # BDD end-to-end tests
└── HLD.md
└── LLD.md
└── SRS.md
```
