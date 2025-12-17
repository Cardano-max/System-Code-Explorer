# System Code Explorer

https://github.com/user-attachments/assets/473d40af-1fe4-4c3f-91af-8373e25b1ede

**System Code Explorer** is an AST-based, TreeSitter-style navigation tool for **large Python codebases**.  
It converts raw source code into an **interactive system map** that lets you reason about structure, ownership, and behavior — without running the system.

This tool was built to make **complex AI / ML / distributed systems understandable** at a glance.

---

## ✨ Key Features

- **AST-based static analysis** (no execution required)
- Multi-column, transactional navigation  
  *(module → class → method → details)*
- Breadcrumb-style exploration (clean state resets on context switch)
- Rich inspection of:
  - Docstrings
  - Parameters
  - Return types
- **One-click jump to exact definition & line**  
  (VS Code / Cursor deep-linking)
- Designed for **large, real-world systems**, not toy projects

---

## 🧠 Why This Exists

Most code browsers are:
- File-centric
- Flat
- Optimized for editing, not understanding

System Code Explorer is **structure-first**, not file-first.

It answers questions like:
- *What are the real components of this system?*
- *Where does intelligence vs storage vs orchestration live?*
- *How do classes and behaviors evolve across the codebase?*

---

## 🛠️ Tech Stack

- **Python** – AST extraction (`ast`)
- **React** – Interactive explorer UI
- **VS Code / Cursor** – Editor deep-link integration

No backend.  
No database.  
No runtime coupling.

---

## 🚀 How It Works (High Level)

1. **Extract**
   - Parse Python files using AST
   - Collect modules, classes, methods, docstrings, and line numbers

2. **Normalize**
   - Convert raw AST output into a UI-friendly structure

3. **Explore**
   - Load the generated structure into the React UI
   - Navigate the system visually
   - Jump directly to source definitions in your editor

---

## 📦 Usage (Basic)

1. Run the AST extractor on a Python project  
2. Normalize the extracted structure  
3. Launch the UI  
4. Explore:

```text
Components → Classes → Methods → Definitions
```

The tool is **codebase-agnostic** — it works on any Python project with minimal configuration.

---

## 🔗 Editor Integration

The explorer generates deep links like:

```text
vscode://file/absolute/path/to/file.py:42
```

This enables:
- Exact file + line jumps
- Zero manual searching
- Seamless navigation between **system view ↔ source code**

---

## 🎯 Use Cases

- Understanding legacy codebases
- AI / ML system architecture review
- Research code audits
- Onboarding new engineers
- Conference demos & technical talks

---

## 📄 License

MIT License — free to use, modify, and extend.

---

## 🤝 Contributions

Contributions are welcome:
- AST enhancements
- UI/UX improvements
- Cross-file symbol linking
- Language extensions

Open an issue or submit a PR.

---

### Final note

This is not a “code viewer.”  
It’s a **system-thinking tool**.

If you’ve ever felt lost inside a large Python project — this was built for you.
