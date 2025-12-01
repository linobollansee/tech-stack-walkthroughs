# Programming Languages Walkthrough

## Python
### Basic Script
```python
# hello.py
def greet(name):
    return f"Hello, {name}!"

if __name__ == "__main__":
    print(greet("World"))
```

**Run:** `python hello.py`

### Use Cases
- Data analysis, web backends, automation, ML/AI

---

## JavaScript
### Basic Script
```javascript
// hello.js
function greet(name) {
    return `Hello, ${name}!`;
}

console.log(greet("World"));
```

**Run:** `node hello.js`

### Use Cases
- Web development (frontend/backend), mobile apps, desktop apps

---

## TypeScript
### Basic Script
```typescript
// hello.ts
function greet(name: string): string {
    return `Hello, ${name}!`;
}

console.log(greet("World"));
```

**Compile & Run:**
```bash
tsc hello.ts
node hello.js
```

### Use Cases
- Type-safe JavaScript for large-scale applications

---

## C++
### Basic Script
```cpp
// hello.cpp
#include <iostream>
#include <string>

std::string greet(const std::string& name) {
    return "Hello, " + name + "!";
}

int main() {
    std::cout << greet("World") << std::endl;
    return 0;
}
```

**Compile & Run:**
```bash
g++ hello.cpp -o hello
./hello
```

### Use Cases
- Systems programming, game engines, high-performance applications

---

## Rust
### Basic Script
```rust
// hello.rs
fn greet(name: &str) -> String {
    format!("Hello, {}!", name)
}

fn main() {
    println!("{}", greet("World"));
}
```

**Compile & Run:**
```bash
rustc hello.rs
./hello
```

### Use Cases
- Systems programming, WebAssembly, safe concurrent applications

---

## Bash Script
### Basic Script
```bash
#!/bin/bash
# hello.sh

greet() {
    echo "Hello, $1!"
}

greet "World"
```

**Run:** `bash hello.sh`

### Use Cases
- Linux/Unix automation, deployment scripts, system administration

---

## PowerShell
### Basic Script
```powershell
# hello.ps1
function Greet {
    param([string]$Name)
    Write-Output "Hello, $Name!"
}

Greet -Name "World"
```

**Run:** `powershell -File hello.ps1`

### Use Cases
- Windows automation, system administration, DevOps tasks
