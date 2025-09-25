# Function Scope Identifier using LLVM Clang Preprocessor

## 📌 Overview
This project implements a **Function Scope Identifier** using the **LLVM Clang Preprocessor**.  
It parses C/C++ source files to identify and analyze function scopes, providing insights for  
static code analysis, compiler research, and program understanding.

The project is built using **C++ with LLVM/Clang libraries** and is managed through **CMake**.

---

## ✨ Features
- Identifies and extracts function scopes from C/C++ code.
- Supports multiple test files (`test.c`, `big_test.cpp`, etc.).
- Uses LLVM Clang frontend for preprocessing and AST traversal.
- Modular design with `src/` and `include/` directories.
- Easily extendable for advanced static analysis tasks.

---

## 🛠️ Requirements
- **CMake** (>= 3.10 recommended)  
- **LLVM + Clang libraries** (development headers)  
- **C++17 compiler** (GCC/Clang/MSVC)

---

## ⚙️ Installation & Build
1. Clone the repository:
   ```bash
   git clone https://github.com/ARUNKUMARGV12/Function-Scope-Identifier-Using-LLVM-Clang-Preprocessor.git
   cd Function-Scope-Identifier-Using-LLVM-Clang-Preprocessor/FunctionScopeIdentifier
