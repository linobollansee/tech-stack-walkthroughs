# DevOps & Tools Walkthrough

## Git
### Basic Commands
```bash
# Initialize repository
git init

# Configure user
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Clone repository
git clone https://github.com/username/repo.git

# Check status
git status

# Stage files
git add file.txt
git add .

# Commit changes
git commit -m "Add new feature"

# View history
git log
git log --oneline --graph

# Create branch
git branch feature-branch
git checkout -b feature-branch

# Switch branches
git checkout main

# Merge branch
git merge feature-branch

# Push to remote
git push origin main

# Pull from remote
git pull origin main

# Stash changes
git stash
git stash pop

# Undo changes
git checkout -- file.txt
git reset HEAD file.txt
git revert <commit-hash>
```

### Use Cases
- Version control, collaboration, code history, branching workflows

---

## GitHub
### Repository Setup
```bash
# Create repo on GitHub, then:
git remote add origin https://github.com/username/repo.git
git push -u origin main
```

### Pull Request Workflow
1. Fork repository
2. Create feature branch: `git checkout -b my-feature`
3. Make changes and commit
4. Push to your fork: `git push origin my-feature`
5. Open Pull Request on GitHub
6. Review and merge

### GitHub CLI
```bash
# Install gh CLI from cli.github.com

# Authenticate
gh auth login

# Create repo
gh repo create my-project --public

# Clone repo
gh repo clone username/repo

# Create PR
gh pr create --title "Add feature" --body "Description"

# List PRs
gh pr list

# View PR
gh pr view 123

# Merge PR
gh pr merge 123
```

### Use Cases
- Code hosting, collaboration, CI/CD, project management, code review

---

## GitHub Actions
### Basic CI Workflow
```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
    
    - name: Install dependencies
      run: npm install
    
    - name: Run tests
      run: npm test
    
    - name: Build
      run: npm run build
```

### Deploy to Production
```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Deploy to Heroku
      uses: akhileshns/heroku-deploy@v3.12.14
      with:
        heroku_api_key: ${{secrets.HEROKU_API_KEY}}
        heroku_app_name: "my-app"
        heroku_email: "email@example.com"
```

### Use Cases
- CI/CD pipelines, automated testing, deployment, scheduled tasks

---

## Docker
### Basic Commands
```bash
# Pull image
docker pull nginx

# List images
docker images

# Run container
docker run -d -p 8080:80 --name my-nginx nginx

# List containers
docker ps
docker ps -a

# Stop container
docker stop my-nginx

# Start container
docker start my-nginx

# Remove container
docker rm my-nginx

# Remove image
docker rmi nginx

# View logs
docker logs my-nginx

# Execute command in container
docker exec -it my-nginx bash

# Build image
docker build -t my-app .

# Push to registry
docker push username/my-app:latest
```

### Dockerfile
```dockerfile
# Dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 3000

CMD ["node", "server.js"]
```

**Build & Run:**
```bash
docker build -t my-app .
docker run -d -p 3000:3000 my-app
```

### Docker Compose
```yaml
# docker-compose.yml
version: '3.8'

services:
  web:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://db:5432/myapp
    depends_on:
      - db
    volumes:
      - ./src:/app/src
  
  db:
    image: postgres:15
    environment:
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=myapp
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

volumes:
  postgres_data:
```

**Commands:**
```bash
docker-compose up -d
docker-compose down
docker-compose logs -f
docker-compose exec web bash
```

### Use Cases
- Containerization, consistent environments, microservices, deployment

---

## NPM
### Basic Commands
```bash
# Initialize project
npm init
npm init -y

# Install package
npm install express
npm install --save-dev jest

# Install globally
npm install -g nodemon

# Install specific version
npm install lodash@4.17.21

# Update packages
npm update
npm outdated

# Uninstall package
npm uninstall express

# Run scripts
npm run build
npm test
npm start

# List installed packages
npm list
npm list -g --depth=0

# Audit security
npm audit
npm audit fix

# Publish package
npm publish
```

### package.json
```json
{
  "name": "my-app",
  "version": "1.0.0",
  "description": "My application",
  "main": "index.js",
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js",
    "test": "jest",
    "build": "webpack --mode production"
  },
  "dependencies": {
    "express": "^4.18.2"
  },
  "devDependencies": {
    "jest": "^29.5.0",
    "nodemon": "^2.0.22"
  }
}
```

### Use Cases
- Package management, dependency resolution, scripts, publishing

---

## Nodemon
### Basic Usage
```bash
# Install globally
npm install -g nodemon

# Install locally
npm install --save-dev nodemon

# Run with nodemon
nodemon server.js

# Watch specific files
nodemon --watch src server.js

# Ignore files
nodemon --ignore tests/ server.js

# Delay restart
nodemon --delay 2 server.js
```

### nodemon.json Configuration
```json
{
  "watch": ["src"],
  "ext": "js,json",
  "ignore": ["src/**/*.test.js"],
  "exec": "node server.js",
  "env": {
    "NODE_ENV": "development"
  }
}
```

### Use Cases
- Auto-restart Node.js apps on file changes, development productivity

---

## CMake
### Basic CMakeLists.txt
```cmake
# CMakeLists.txt
cmake_minimum_required(VERSION 3.10)
project(MyProject)

set(CMAKE_CXX_STANDARD 17)

# Add executable
add_executable(myapp main.cpp utils.cpp)

# Add library
add_library(mylib STATIC lib.cpp)

# Link library
target_link_libraries(myapp mylib)

# Include directories
target_include_directories(myapp PRIVATE include)

# Find packages
find_package(OpenCV REQUIRED)
target_link_libraries(myapp ${OpenCV_LIBS})
```

### Build Process
```bash
# Create build directory
mkdir build
cd build

# Generate build files
cmake ..

# Build project
cmake --build .

# Or use make
make

# Run executable
./myapp
```

### Use Cases
- C/C++ build system, cross-platform compilation, dependency management

---

## Gitpod
### .gitpod.yml Configuration
```yaml
# .gitpod.yml
tasks:
  - name: Setup
    init: |
      npm install
      npm run build
    command: npm run dev

ports:
  - port: 3000
    onOpen: open-preview
    visibility: public

vscode:
  extensions:
    - dbaeumer.vscode-eslint
    - esbenp.prettier-vscode

github:
  prebuilds:
    master: true
    branches: true
    pullRequests: true
```

### Usage
```bash
# Open workspace from GitHub
https://gitpod.io/#https://github.com/username/repo

# Or add button to README
[![Open in Gitpod](https://gitpod.io/button/open-in-gitpod.svg)](https://gitpod.io/#https://github.com/username/repo)
```

### Use Cases
- Cloud development environments, instant dev setup, collaborative coding
