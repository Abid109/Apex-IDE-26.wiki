# Welcome to the Apex Architect IDE Wiki
Welcome to the central homepage for the **Apex Architect IDE** documentation. Apex Architect is a browser-based, multi-language development environment engineered to bring code editing, web sandboxing, and real-time AI assistance into a single unified workspace.
Whether you are looking to run local scripts, prototype a responsive web interface, or experiment with the latest open-source large language models, this wiki contains everything you need to get configured and coding.
## Wiki navigation 

[[wiki full]]

[[Monaco Editor Integration & Core Lifecycle]]

## 🛠️ Feature Overview
### 1. Code Editor & In-Browser Runtimes
The main workspace features a responsive split-panel design powered by the **Monaco Editor**.
 * **Multi-Language Support**: Write and execute Python, JavaScript, TypeScript, Java, Rust, C++, and SQL.
 * **Zero-Server Python Execution**: Run Python scripts locally in your browser using the integrated **Skulpt** engine.
 * **Interactive Terminal**: Instantly inspect program output, log system status, or trap runtime exceptions.
### 2. Web Development Sandbox
A dedicated environment tailored for front-end engineers to build and see changes instantly.
 * **Separated Workspaces**: Dedicated tabs to organize your HTML, CSS, and JavaScript independently.
 * **Live Preview**: An embedded iframe that dynamically bundles and re-renders your components in real time as you edit.
### 3. Integrated AI Assistant
An interactive chat interface built into the sidebar layout to provide immediate debugging, explanation, and code generation.
 * **Provider Ecosystem**: Powered by the **OpenRouter API** for flexible LLM switching.
 * **Model Selection**: Toggle instantly between specialized and free models from DeepSeek, OpenAI, Google, Poolside, Liquid AI, and more.
## 🧳 Under the Hood (Tech Stack)
Apex Architect leverages premium browser-side libraries to eliminate the need for an external backend compile loop:
| Library / Tool | Purpose | Source |
|---|---|---|
| **Monaco Editor** | Core code editor interface, syntax highlighting, and layout management. | CDNJS |
| **Skulpt & Stdlib** | Browser-side Python 3 compilation and direct stdout translation. | Skulpt.org |
| **TypeScript** | Dynamic compilation of static types down to executable vanilla JS. | CDNJS |
| **SQL.js (WASM)** | Relational database simulation directly inside memory. | CDNJS |
## 📝 Current Build Status
 * **Current Version**: v1.8.0
 * **Default AI Model**: poolside/laguna-m.1:free
 * **Deployment Environment**: Standard web browser client (Edge, Chrome, Firefox, Safari)
*Apex Architect IDE — Redefining client-side development environments.*
