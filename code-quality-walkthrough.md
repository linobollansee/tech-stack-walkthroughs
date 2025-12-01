# Code Quality Tools Walkthrough

## ESLint
### Setup for JavaScript/Node.js
```bash
# Install ESLint
npm install --save-dev eslint

# Initialize configuration
npx eslint --init
```

### .eslintrc.json Configuration
```json
{
  "env": {
    "browser": true,
    "es2021": true,
    "node": true
  },
  "extends": [
    "eslint:recommended"
  ],
  "parserOptions": {
    "ecmaVersion": "latest",
    "sourceType": "module"
  },
  "rules": {
    "indent": ["error", 2],
    "linebreak-style": ["error", "unix"],
    "quotes": ["error", "single"],
    "semi": ["error", "always"],
    "no-unused-vars": "warn",
    "no-console": "off",
    "prefer-const": "error",
    "no-var": "error"
  }
}
```

### For React
```json
{
  "extends": [
    "eslint:recommended",
    "plugin:react/recommended",
    "plugin:react-hooks/recommended"
  ],
  "plugins": ["react", "react-hooks"],
  "settings": {
    "react": {
      "version": "detect"
    }
  },
  "rules": {
    "react/prop-types": "off",
    "react/react-in-jsx-scope": "off"
  }
}
```

### For TypeScript
```json
{
  "parser": "@typescript-eslint/parser",
  "extends": [
    "eslint:recommended",
    "plugin:@typescript-eslint/recommended"
  ],
  "plugins": ["@typescript-eslint"],
  "rules": {
    "@typescript-eslint/no-unused-vars": ["warn"],
    "@typescript-eslint/explicit-function-return-type": "off"
  }
}
```

### .eslintignore
```
node_modules/
dist/
build/
coverage/
*.min.js
```

### package.json Scripts
```json
{
  "scripts": {
    "lint": "eslint .",
    "lint:fix": "eslint . --fix"
  }
}
```

### Run ESLint
```bash
# Lint all files
npm run lint

# Auto-fix issues
npm run lint:fix

# Lint specific file
npx eslint file.js

# Lint and format output
npx eslint . --format table
```

### VS Code Integration
```json
// .vscode/settings.json
{
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "eslint.validate": [
    "javascript",
    "javascriptreact",
    "typescript",
    "typescriptreact"
  ]
}
```

### Use Cases
- JavaScript/TypeScript linting, code quality enforcement
- Catching bugs, enforcing style, team consistency

---

## Prettier
### Setup
```bash
# Install Prettier
npm install --save-dev prettier

# Install ESLint integration (optional)
npm install --save-dev eslint-config-prettier eslint-plugin-prettier
```

### .prettierrc Configuration
```json
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": true,
  "printWidth": 80,
  "tabWidth": 2,
  "useTabs": false,
  "arrowParens": "avoid",
  "endOfLine": "lf"
}
```

### .prettierignore
```
node_modules/
dist/
build/
coverage/
*.min.js
package-lock.json
yarn.lock
```

### package.json Scripts
```json
{
  "scripts": {
    "format": "prettier --write .",
    "format:check": "prettier --check ."
  }
}
```

### Run Prettier
```bash
# Format all files
npm run format

# Check formatting
npm run format:check

# Format specific file
npx prettier --write src/index.js

# Format specific directory
npx prettier --write "src/**/*.js"
```

### ESLint + Prettier Integration
```json
// .eslintrc.json
{
  "extends": [
    "eslint:recommended",
    "plugin:prettier/recommended"
  ],
  "plugins": ["prettier"],
  "rules": {
    "prettier/prettier": "error"
  }
}
```

### VS Code Integration
```json
// .vscode/settings.json
{
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true,
  "[javascript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[typescript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[json]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  }
}
```

### Git Hook with Husky
```bash
# Install husky and lint-staged
npm install --save-dev husky lint-staged

# Initialize husky
npx husky init

# Add pre-commit hook
echo "npx lint-staged" > .husky/pre-commit
```

### package.json (lint-staged)
```json
{
  "lint-staged": {
    "*.{js,jsx,ts,tsx}": [
      "eslint --fix",
      "prettier --write"
    ],
    "*.{json,css,md}": [
      "prettier --write"
    ]
  }
}
```

### Pre-commit Hook Example
```bash
#!/bin/sh
# .husky/pre-commit

npm run lint
npm run format:check
```

### Example Before/After
**Before:**
```javascript
const foo={bar:1,baz:2}
function hello(name){return "Hello, "+name+"!"}
const arr=[1,2,3,4,5,]
```

**After Prettier:**
```javascript
const foo = { bar: 1, baz: 2 };
function hello(name) {
  return 'Hello, ' + name + '!';
}
const arr = [1, 2, 3, 4, 5];
```

### Combined Workflow
```bash
# Install both
npm install --save-dev eslint prettier eslint-config-prettier

# Create configs
echo '{"extends": ["eslint:recommended", "prettier"]}' > .eslintrc.json
echo '{"semi": true, "singleQuote": true}' > .prettierrc

# Add scripts
npm pkg set scripts.lint="eslint ."
npm pkg set scripts.format="prettier --write ."

# Run both
npm run lint
npm run format
```

### CI/CD Integration (GitHub Actions)
```yaml
# .github/workflows/lint.yml
name: Lint & Format

on: [push, pull_request]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm install
      - run: npm run lint
      - run: npm run format:check
```

### Use Cases
- Code formatting, style consistency, opinionated formatting
- Works with JavaScript, TypeScript, JSON, CSS, Markdown, etc.
- Team collaboration, automatic formatting, pre-commit checks
