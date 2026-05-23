# Monaco Editor Integration & Core Lifecycle
This guide documents how the **Apex Architect IDE** initializes, manages, and executes code using the Monaco Editor and its associated lifecycle scripts.
## 1. Editor Initialization
The integration relies on the **Monaco Editor** library, loaded via cdnjs.
 * **Setup**: The IDE uses require.config to point to the library’s source files.
 * **Instantiation**: The monaco.editor.create method is used to initialize the main editor panel with a default Python snippet.
 * **Web View Components**: Separate editor instances are created for HTML, CSS, and JS, linked to specific DOM slots (htmlSlot, cssSlot, jsSlot).
## 2. Lifecycle & Data Flow
The editor lifecycle is managed through event-driven updates, ensuring the UI remains synchronized with the code content.
### Model Content Changes
 * **Web Preview**: The IDE attaches a listener onDidChangeModelContent to the HTML, CSS, and JS editors. Whenever a user modifies these models, the updatePreview function triggers, serializing the content into an iframe's srcdoc attribute.
 * **Language Switching**: When the language dropdown changes, the IDE calls monaco.editor.setModelLanguage to update the syntax highlighting rules and replaces the editor value with a corresponding snippet from the SNIPPETS object.
### Execution Lifecycle
 1. **Trigger**: The user clicks the **Run** button, which initiates an async function.
 2. **Preparation**: The terminal is cleared (terminal.innerHTML = "").
 3. **Language Routing**:
   * **Python**: The code is passed to the **Skulpt** runtime, configured with Sk.importMainWithBody to execute within the browser context.
   * **JavaScript**: The code is executed using eval(). The console.log function is temporarily overridden to route output directly to the IDE terminal.
   * **Other Languages (Java, Rust, C++, SQL)**: The IDE performs pattern matching on keywords (e.g., println!, System.out.println, cout) to simulate execution results.
 4. **Output**: Results are appended to the terminal element, with color-coded classes (.ok, .err, .sys) providing feedback on the process state.
## 3. Resizable Components
The editor workspace includes a dragbar that allows users to adjust the width of the editor panel dynamically.
 * **Logic**: The IDE tracks a dragging boolean.
 * **Event Handling**: On mousedown, dragging is enabled. On mousemove, the leftPanel width is updated based on clientX coordinates. On mouseup, the state is reset.