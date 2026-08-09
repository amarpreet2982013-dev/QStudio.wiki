# Welcome to the QStudio wiki!

Welcome to the **QStudio Wiki** — the official knowledge base for the QStudio quantum integrated development environment.

QStudio is a cross-platform desktop IDE for quantum software development built with **Electron, React, TypeScript, and a modular compiler/simulator architecture**.

---

## Project Overview

QStudio provides a modern environment for:

* Quantum program authoring
* Compilation and semantic analysis
* OpenQASM generation
* State-vector simulation
* Circuit visualization
* Quantum debugging
* AI-assisted development workflows
* Extension-based customization

Repository: **https://github.com/amarpreet2982013-dev/QStudio**

---

## Current Development Status

### Phase 1 — IDE Foundation ✅

* Electron application shell
* Monaco editor integration
* File explorer
* Terminal integration
* Extension framework
* Project documentation structure

### Phase 2 — Quantum Core ✅

* Lexer and parser
* Abstract Syntax Tree (AST)
* Semantic analysis
* Intermediate Representation (IR)
* OpenQASM generation
* Circuit model generation
* State-vector simulator
* AST Explorer
* Circuit visualization panel
* Quantum debugger infrastructure
* Workspace indexing service

### Phase 3 — Planned 🚧

* Noise simulation
* Hardware backend integration
* Quantum notebooks
* Advanced visualization tools
* Collaboration features
* Packaging and auto-update system

---

## Wiki Navigation

### Getting Started

* [[Installation Guide]]
* [[Development Setup]]
* [[Building QStudio]]

### Architecture

* [[System Architecture]]
* [[Compiler Pipeline]]
* [[Simulator Architecture]]
* [[Electron IPC Design]]
* [[Extension System]]

### User Guides

* [[Using the Editor]]
* [[Working with AST Explorer]]
* [[Running Quantum Simulations]]
* [[Using the Debugger]]
* [[AI Assistant Configuration]]

### Developer Documentation

* [[Code Style]]
* [[Testing Guide]]
* [[Adding Compiler Passes]]
* [[Creating Extensions]]
* [[Contributing Workflow]]

---

## Example Quantum Program

```silq
qubit q0
qubit q1

H q0
CNOT q0 q1

measure q0
measure q1
```

This program creates a **Bell state**, demonstrating superposition and entanglement.

---

## Roadmap

### Short-Term Goals

* Stabilize the Phase 2 compiler pipeline
* Improve simulator accuracy
* Expand automated test coverage
* Polish the debugging experience

### Long-Term Vision

QStudio aims to become a **professional open-source quantum software engineering platform** that supports multiple quantum languages, simulators, hardware providers, and collaborative development workflows.

---

## Maintainer

**Amarpreet Singh**

* GitHub: **@amarpreet2982013-dev**
* Role: **Founder & Lead Developer**

---

## Contributing

Contributions are welcome. Please read the repository's **CONTRIBUTING.md** document before opening issues or pull requests.

---

## License

QStudio is released under the **MIT License**.

---

Thank you for visiting the QStudio Wiki and supporting the development of an open, extensible, and educational quantum development platform. ⚛️🚀
