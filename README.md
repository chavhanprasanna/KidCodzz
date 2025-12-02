# KidCode Visual Interpreter 🎨  
### _by **Prasanna Chavhan** — where code meets creativity_

KidCode is an educational programming language and visual interpreter designed to make learning to code fun, visual, and interactive.  
Control a friendly turtle named **Cody** who draws shapes, patterns, and artwork based on your commands.

---

## 👨‍💻 About the Creator  
Hi! I’m **Prasanna Chavhan**, and I built KidCode to simplify how beginners learn programming.  
With instant visual feedback and a clean syntax, KidCode helps young learners understand logic, loops, functions, and more — all through drawing.

---

## 🏗️ Project Structure (Maven Multi-Module)

This repository is structured into three modules:

- **kidcode-core**  
  Pure Java engine containing the lexer, parser, AST, evaluator, and event-driven execution model.

- **kidcode-desktop**  
  Desktop GUI (Swing) and CLI runner that consumes events from the core to visualize Cody.

- **kidcode-web**  
  Spring Boot backend + modern web frontend with Monaco editor, live validation, and HTML5 canvas.

---

## ✨ Features

### 🎯 Language Features
- Variables, arithmetic, and lists  
- Loops (`repeat`) and conditionals (`if`, `else`)  
- Functions  
- Strings and messages  
- Clean, beginner-friendly syntax  

### 🎨 Visual Features
- Real-time drawing of Cody on canvas  
- Pen control (up, down)  
- Color selection  
- Desktop + Web visualization  
- Output log for messages and errors  

### 🌐 Web API + Frontend
- `POST /api/execute` — run code and receive event stream  
- `POST /api/validate` — validate syntax for Monaco squiggles  
- Responsive UI with live feedback  

### 🔒 Safety & Stability
- Execution timeout (protects against infinite loops)  
- Detailed error diagnostics with line numbers  
- Event-driven UI stays responsive during execution  

---

## 🚀 Getting Started

### Prerequisites
- Java **17+**
- Maven

### Build All Modules
```bash
git clone <repository-url>
cd KidCode
mvn clean package
