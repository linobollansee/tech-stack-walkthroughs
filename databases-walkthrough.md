# Databases Walkthrough

## PostgreSQL
### Basic Setup & Usage
**Install:** Download from postgresql.org or use package manager

**Connect via psql:**
```bash
psql -U postgres
```

**Create Database & Table:**
```sql
-- Create database
CREATE DATABASE myapp;

-- Connect to database
\c myapp

-- Create table
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Insert data
INSERT INTO users (name, email) VALUES 
    ('John Doe', 'john@example.com'),
    ('Jane Smith', 'jane@example.com');

-- Query data
SELECT * FROM users;

-- Update data
UPDATE users SET name = 'John Smith' WHERE id = 1;

-- Delete data
DELETE FROM users WHERE id = 2;

-- Create index
CREATE INDEX idx_users_email ON users(email);
```

### Using with Python
```python
import psycopg2

# Connect
conn = psycopg2.connect(
    host="localhost",
    database="myapp",
    user="postgres",
    password="password"
)

cur = conn.cursor()

# Query
cur.execute("SELECT * FROM users")
rows = cur.fetchall()
for row in rows:
    print(row)

# Insert
cur.execute(
    "INSERT INTO users (name, email) VALUES (%s, %s)",
    ("Alice", "alice@example.com")
)
conn.commit()

cur.close()
conn.close()
```

### Using with Node.js
```javascript
const { Pool } = require('pg');

const pool = new Pool({
    host: 'localhost',
    database: 'myapp',
    user: 'postgres',
    password: 'password',
    port: 5432,
});

// Query
async function getUsers() {
    const result = await pool.query('SELECT * FROM users');
    console.log(result.rows);
}

// Insert
async function addUser(name, email) {
    await pool.query(
        'INSERT INTO users (name, email) VALUES ($1, $2)',
        [name, email]
    );
}

getUsers();
```

### Use Cases
- Relational database with ACID compliance
- Complex queries, transactions, JSON support
- Production web applications

---

## SQLite
### Basic Setup & Usage
**Built-in with Python**, no installation needed!

**Using via Command Line:**
```bash
# Create/open database
sqlite3 myapp.db

# Create table
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    email TEXT UNIQUE NOT NULL,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

# Insert data
INSERT INTO users (name, email) VALUES 
    ('John Doe', 'john@example.com'),
    ('Jane Smith', 'jane@example.com');

# Query
SELECT * FROM users;

# Exit
.exit
```

### Using with Python
```python
import sqlite3

# Connect (creates file if doesn't exist)
conn = sqlite3.connect('myapp.db')
cur = conn.cursor()

# Create table
cur.execute('''
    CREATE TABLE IF NOT EXISTS users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT NOT NULL,
        email TEXT UNIQUE NOT NULL
    )
''')

# Insert
cur.execute(
    "INSERT INTO users (name, email) VALUES (?, ?)",
    ("Alice", "alice@example.com")
)
conn.commit()

# Query
cur.execute("SELECT * FROM users")
rows = cur.fetchall()
for row in rows:
    print(row)

# Close
conn.close()
```

### Using with Node.js
```javascript
const sqlite3 = require('sqlite3').verbose();

// Connect
const db = new sqlite3.Database('myapp.db');

// Create table
db.run(`
    CREATE TABLE IF NOT EXISTS users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT NOT NULL,
        email TEXT UNIQUE NOT NULL
    )
`);

// Insert
db.run(
    "INSERT INTO users (name, email) VALUES (?, ?)",
    ["Bob", "bob@example.com"],
    function(err) {
        if (err) console.error(err);
        console.log(`Inserted row with ID: ${this.lastID}`);
    }
);

// Query
db.all("SELECT * FROM users", [], (err, rows) => {
    if (err) throw err;
    rows.forEach(row => console.log(row));
});

// Close
db.close();
```

### Use Cases
- Embedded database, serverless
- Mobile apps, desktop applications, prototyping
- Small to medium web applications
- Local data storage
