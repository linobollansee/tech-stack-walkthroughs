# Backend Development Walkthrough

## Node.js
### Basic HTTP Server
```javascript
// server.js
const http = require('http');

const server = http.createServer((req, res) => {
    res.writeHead(200, { 'Content-Type': 'text/plain' });
    res.end('Hello from Node.js!');
});

const PORT = 3000;
server.listen(PORT, () => {
    console.log(`Server running on port ${PORT}`);
});
```

**Run:** `node server.js`

### Use Cases
- Server-side JavaScript runtime, RESTful APIs, real-time applications

---

## Express.js
### Basic REST API
```javascript
// app.js
const express = require('express');
const app = express();

app.use(express.json());

app.get('/', (req, res) => {
    res.json({ message: 'Welcome to Express API' });
});

app.get('/users/:id', (req, res) => {
    res.json({ id: req.params.id, name: 'John Doe' });
});

app.post('/users', (req, res) => {
    const { name } = req.body;
    res.status(201).json({ id: 1, name });
});

const PORT = 3000;
app.listen(PORT, () => {
    console.log(`Express server running on port ${PORT}`);
});
```

**Install & Run:**
```bash
npm install express
node app.js
```

### Use Cases
- Web applications, RESTful APIs, middleware-based architecture

---

## NestJS
### Basic Controller
```typescript
// app.controller.ts
import { Controller, Get, Post, Body } from '@nestjs/common';

@Controller('users')
export class UsersController {
    @Get()
    findAll() {
        return [{ id: 1, name: 'John' }];
    }

    @Post()
    create(@Body() createUserDto: any) {
        return { id: 2, ...createUserDto };
    }
}

// main.ts
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';

async function bootstrap() {
    const app = await NestFactory.create(AppModule);
    await app.listen(3000);
}
bootstrap();
```

**Setup:**
```bash
npm i -g @nestjs/cli
nest new project-name
npm run start
```

### Use Cases
- Enterprise-grade Node.js applications, TypeScript-first, dependency injection

---

## Next.js
### Basic Page
```javascript
// pages/index.js
export default function Home() {
    return (
        <div>
            <h1>Welcome to Next.js</h1>
            <p>Server-side rendered React application</p>
        </div>
    );
}

// pages/api/hello.js
export default function handler(req, res) {
    res.status(200).json({ message: 'Hello from API' });
}
```

**Setup:**
```bash
npx create-next-app@latest my-app
cd my-app
npm run dev
```

### Use Cases
- React framework with SSR/SSG, API routes, full-stack applications

---

## Django
### Basic API
```python
# views.py
from django.http import JsonResponse
from django.views.decorators.csrf import csrf_exempt
import json

def index(request):
    return JsonResponse({'message': 'Welcome to Django'})

@csrf_exempt
def users(request):
    if request.method == 'GET':
        return JsonResponse({'users': [{'id': 1, 'name': 'John'}]})
    elif request.method == 'POST':
        data = json.loads(request.body)
        return JsonResponse({'id': 2, 'name': data.get('name')})

# urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('', views.index),
    path('users/', views.users),
]
```

**Setup:**
```bash
pip install django
django-admin startproject myproject
python manage.py runserver
```

### Use Cases
- Full-featured web framework, ORM, admin panel, rapid development

---

## Flask
### Basic API
```python
# app.py
from flask import Flask, jsonify, request

app = Flask(__name__)

@app.route('/')
def index():
    return jsonify({'message': 'Welcome to Flask'})

@app.route('/users', methods=['GET', 'POST'])
def users():
    if request.method == 'GET':
        return jsonify({'users': [{'id': 1, 'name': 'John'}]})
    else:
        data = request.get_json()
        return jsonify({'id': 2, 'name': data.get('name')}), 201

if __name__ == '__main__':
    app.run(debug=True)
```

**Setup:**
```bash
pip install flask
python app.py
```

### Use Cases
- Lightweight Python web framework, RESTful APIs, microservices

---

## .NET
### Basic Web API
```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("/", () => new { message = "Welcome to .NET" });

app.MapGet("/users/{id}", (int id) => 
    new { id, name = "John Doe" });

app.MapPost("/users", (User user) => 
    Results.Created($"/users/{user.Id}", user));

app.Run();

record User(int Id, string Name);
```

**Setup:**
```bash
dotnet new webapi -n MyApi
dotnet run
```

### Use Cases
- Cross-platform framework, high performance, enterprise applications

---

## Gunicorn
### Deploy Flask/Django
```bash
# Install
pip install gunicorn

# Run Flask app
gunicorn -w 4 -b 0.0.0.0:8000 app:app

# Run Django app
gunicorn -w 4 -b 0.0.0.0:8000 myproject.wsgi:application

# With config file
gunicorn -c gunicorn_config.py app:app
```

**gunicorn_config.py:**
```python
workers = 4
bind = "0.0.0.0:8000"
timeout = 120
accesslog = "access.log"
errorlog = "error.log"
```

### Use Cases
- WSGI HTTP server for Python web apps, production deployment
