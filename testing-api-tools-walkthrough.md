# Testing & API Tools Walkthrough

## Jest
### Basic Unit Testing
```javascript
// math.js
function add(a, b) {
    return a + b;
}

function multiply(a, b) {
    return a * b;
}

module.exports = { add, multiply };

// math.test.js
const { add, multiply } = require('./math');

describe('Math functions', () => {
    test('add should return sum of two numbers', () => {
        expect(add(2, 3)).toBe(5);
        expect(add(-1, 1)).toBe(0);
    });

    test('multiply should return product', () => {
        expect(multiply(2, 3)).toBe(6);
        expect(multiply(0, 10)).toBe(0);
    });
});
```

**Run:**
```bash
npm install --save-dev jest
npm test
```

### Async Testing
```javascript
// api.js
async function fetchUser(id) {
    const response = await fetch(`https://api.example.com/users/${id}`);
    return response.json();
}

module.exports = { fetchUser };

// api.test.js
const { fetchUser } = require('./api');

describe('API functions', () => {
    test('fetchUser returns user data', async () => {
        const user = await fetchUser(1);
        expect(user).toHaveProperty('id');
        expect(user).toHaveProperty('name');
    });
});
```

### Mocking
```javascript
// service.test.js
jest.mock('./database');
const db = require('./database');
const { getUser } = require('./service');

test('getUser calls database', async () => {
    db.query.mockResolvedValue({ id: 1, name: 'John' });
    
    const user = await getUser(1);
    
    expect(db.query).toHaveBeenCalledWith('SELECT * FROM users WHERE id = ?', [1]);
    expect(user.name).toBe('John');
});
```

### package.json Configuration
```json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:coverage": "jest --coverage"
  },
  "jest": {
    "testEnvironment": "node",
    "coveragePathIgnorePatterns": ["/node_modules/"],
    "testMatch": ["**/__tests__/**/*.js", "**/?(*.)+(spec|test).js"]
  }
}
```

### Use Cases
- JavaScript unit testing, integration testing, mocking, snapshots

---

## Selenium
### Basic Web Automation (Python)
```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.common.keys import Keys
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
import time

# Initialize driver
driver = webdriver.Chrome()

try:
    # Navigate to website
    driver.get("https://www.example.com")
    
    # Find element and interact
    search_box = driver.find_element(By.NAME, "q")
    search_box.send_keys("Selenium Python")
    search_box.send_keys(Keys.RETURN)
    
    # Wait for element
    wait = WebDriverWait(driver, 10)
    results = wait.until(
        EC.presence_of_element_located((By.ID, "search-results"))
    )
    
    # Get text
    print(results.text)
    
    # Click element
    link = driver.find_element(By.LINK_TEXT, "Click here")
    link.click()
    
    # Take screenshot
    driver.save_screenshot("screenshot.png")
    
    time.sleep(2)
    
finally:
    driver.quit()
```

### Test with unittest
```python
import unittest
from selenium import webdriver
from selenium.webdriver.common.by import By

class TestLogin(unittest.TestCase):
    def setUp(self):
        self.driver = webdriver.Chrome()
        self.driver.get("https://example.com/login")
    
    def test_login_success(self):
        driver = self.driver
        driver.find_element(By.NAME, "username").send_keys("testuser")
        driver.find_element(By.NAME, "password").send_keys("password123")
        driver.find_element(By.ID, "login-btn").click()
        
        # Assert redirect to dashboard
        self.assertIn("dashboard", driver.current_url)
    
    def test_login_failure(self):
        driver = self.driver
        driver.find_element(By.NAME, "username").send_keys("wronguser")
        driver.find_element(By.NAME, "password").send_keys("wrongpass")
        driver.find_element(By.ID, "login-btn").click()
        
        # Assert error message
        error = driver.find_element(By.CLASS_NAME, "error")
        self.assertIn("Invalid credentials", error.text)
    
    def tearDown(self):
        self.driver.quit()

if __name__ == "__main__":
    unittest.main()
```

### JavaScript (WebDriverIO)
```javascript
// test/login.test.js
describe('Login page', () => {
    it('should login successfully', async () => {
        await browser.url('https://example.com/login');
        
        await $('#username').setValue('testuser');
        await $('#password').setValue('password123');
        await $('#login-btn').click();
        
        await expect(browser).toHaveUrl('https://example.com/dashboard');
    });
});
```

**Install:** 
- Python: `pip install selenium`
- JavaScript: `npm install --save-dev @wdio/cli`

### Use Cases
- Browser automation, web testing, end-to-end testing, web scraping

---

## Postman
### Making Requests
**Manual Testing in Postman:**
1. Create new request
2. Set method (GET, POST, PUT, DELETE)
3. Enter URL: `https://api.example.com/users`
4. Add headers, auth, body
5. Click Send

### Collection Example
```json
{
  "info": {
    "name": "API Tests",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
  },
  "item": [
    {
      "name": "Get Users",
      "request": {
        "method": "GET",
        "header": [],
        "url": {
          "raw": "{{baseUrl}}/users",
          "host": ["{{baseUrl}}"],
          "path": ["users"]
        }
      },
      "event": [
        {
          "listen": "test",
          "script": {
            "exec": [
              "pm.test('Status code is 200', function () {",
              "    pm.response.to.have.status(200);",
              "});",
              "",
              "pm.test('Response is array', function () {",
              "    var jsonData = pm.response.json();",
              "    pm.expect(jsonData).to.be.an('array');",
              "});"
            ]
          }
        }
      ]
    },
    {
      "name": "Create User",
      "request": {
        "method": "POST",
        "header": [
          {
            "key": "Content-Type",
            "value": "application/json"
          }
        ],
        "body": {
          "mode": "raw",
          "raw": "{\n  \"name\": \"John Doe\",\n  \"email\": \"john@example.com\"\n}"
        },
        "url": {
          "raw": "{{baseUrl}}/users",
          "host": ["{{baseUrl}}"],
          "path": ["users"]
        }
      }
    }
  ],
  "variable": [
    {
      "key": "baseUrl",
      "value": "https://api.example.com"
    }
  ]
}
```

### Newman (CLI Runner)
```bash
# Install
npm install -g newman

# Run collection
newman run collection.json

# With environment
newman run collection.json -e environment.json

# Generate report
newman run collection.json --reporters cli,html --reporter-html-export report.html
```

### Pre-request Script
```javascript
// Set timestamp
pm.environment.set("timestamp", Date.now());

// Generate random data
pm.environment.set("randomEmail", `user${Math.random().toString(36).substring(7)}@example.com`);
```

### Test Script
```javascript
// Test status code
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

// Test response time
pm.test("Response time is less than 500ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(500);
});

// Test JSON structure
pm.test("Response has user data", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData).to.have.property('id');
    pm.expect(jsonData).to.have.property('name');
});

// Save data for next request
pm.environment.set("userId", pm.response.json().id);
```

### Use Cases
- API testing, request building, automated testing, documentation

---

## Swagger (OpenAPI)
### API Documentation
```yaml
# openapi.yaml
openapi: 3.0.0
info:
  title: My API
  version: 1.0.0
  description: API documentation for my application

servers:
  - url: https://api.example.com/v1
    description: Production server

paths:
  /users:
    get:
      summary: Get all users
      tags:
        - Users
      responses:
        '200':
          description: Successful response
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/User'
    
    post:
      summary: Create a new user
      tags:
        - Users
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/UserInput'
      responses:
        '201':
          description: User created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'

  /users/{id}:
    get:
      summary: Get user by ID
      tags:
        - Users
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
      responses:
        '200':
          description: Successful response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
        '404':
          description: User not found

components:
  schemas:
    User:
      type: object
      properties:
        id:
          type: integer
        name:
          type: string
        email:
          type: string
          format: email
        createdAt:
          type: string
          format: date-time
    
    UserInput:
      type: object
      required:
        - name
        - email
      properties:
        name:
          type: string
        email:
          type: string
          format: email
```

### Express.js with Swagger
```javascript
const express = require('express');
const swaggerUi = require('swagger-ui-express');
const YAML = require('yamljs');

const app = express();
const swaggerDocument = YAML.load('./openapi.yaml');

app.use('/api-docs', swaggerUi.serve, swaggerUi.setup(swaggerDocument));

app.get('/users', (req, res) => {
    res.json([{ id: 1, name: 'John' }]);
});

app.listen(3000, () => {
    console.log('Server running on http://localhost:3000');
    console.log('Docs available at http://localhost:3000/api-docs');
});
```

**Install:** `npm install swagger-ui-express yamljs`

### Use Cases
- API documentation, interactive API testing, code generation, standardization
