# Heifer 🐄

A simple Node.js project exploring modern JavaScript tooling and module systems.

## Project Overview

This project is a small experiment with the `cowsay` library, demonstrating basic Node.js module imports and output. It's a minimal project that says "moo" with a personalized greeting.

## What I Learned

### 1. **ES Modules in Node.js**
   - Used `"type": "module"` in `package.json` to enable ES module syntax
   - Imported the `cowsay` package using `import` instead of `require()`
   - Exported custom functions using ES6 `export` syntax

### 2. **JavaScript Bundling with Vite**
   - Set up Vite as a build tool for bundling JavaScript
   - Configured `vite.config.js` for development and production builds
   - Used `vite build` command to generate optimized output in the `dist/` directory

### 3. **Babel Configuration**
   - Created a `.babelrc` configuration file for transpiling modern JavaScript
   - Configured `@babel/preset-env` to support broader browser/Node.js compatibility
   - Installed Babel CLI and core dependencies for code transformation

### 4. **Node Version Management**
   - Used `.nvmrc` to specify a consistent Node.js version across environments
   - Transitioned from NVM (Node Version Manager) to `n` for version management
   - Learned about PATH configuration in shell startup files (`.bashrc`, `.zshrc`, `.zprofile`)

### 5. **Package Management**
   - Managed dependencies with npm (cowsay library)
   - Understood `package.json` structure for scripts, dependencies, and metadata
   - Worked with lock files (`package-lock.json`) for reproducible installs

### 6. **Shell Configuration & Environment Setup**
   - Configured shell profiles for different shells (bash vs zsh)
   - Learned about login shell vs interactive shell differences
   - Set up PATH variables correctly across multiple shell configuration files
   - Resolved conflicts between different version managers (NVM vs n)

### 7. **Development Workflow**
   - Set up npm scripts for building and running the project
   - Organized code into modules (`main.js`, `moo.js`)
   - Created distribution builds for deployment

## Project Structure

```
heifer/
├── main.js          # Entry point using cowsay
├── moo.js           # Custom moo module
├── main.compiled.js # Babel transpiled output
├── dist/            # Built/bundled output
├── package.json     # Project metadata and dependencies
├── vite.config.js   # Vite bundler configuration
├── .babelrc         # Babel transpiler configuration
├── .nvmrc           # Node version specification
└── .gitignore       # Git ignore rules
```

## Running the Project

```bash
# Install dependencies
npm install

# Build with Vite
npm run build

# Run the built project
npm start
```

## Technologies Used

- **Node.js** (v24.14.1)
- **npm** (11.11.0)
- **Vite** - Fast frontend build tool
- **Babel** - JavaScript transpiler
- **cowsay** - ASCII art cow saying things

