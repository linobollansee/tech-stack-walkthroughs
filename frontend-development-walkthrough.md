# Frontend Development Walkthrough

## HTML5
### Basic Page
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Page</title>
</head>
<body>
    <header>
        <h1>Welcome</h1>
        <nav>
            <a href="#home">Home</a>
            <a href="#about">About</a>
        </nav>
    </header>
    <main>
        <section id="home">
            <h2>Home Section</h2>
            <p>This is a basic HTML5 page.</p>
        </section>
    </main>
    <footer>
        <p>&copy; 2025 My Website</p>
    </footer>
</body>
</html>
```

### Use Cases
- Structure web pages with semantic markup
- Forms, media elements, canvas for graphics

---

## CSS3
### Basic Styling
```css
/* styles.css */
body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
    background: linear-gradient(to right, #667eea, #764ba2);
}

header {
    background-color: rgba(255, 255, 255, 0.9);
    padding: 20px;
    box-shadow: 0 2px 5px rgba(0,0,0,0.1);
}

h1 {
    color: #333;
    transition: color 0.3s ease;
}

h1:hover {
    color: #667eea;
}

.card {
    border-radius: 10px;
    box-shadow: 0 4px 6px rgba(0,0,0,0.1);
    padding: 20px;
    background: white;
}
```

### Use Cases
- Style HTML elements, animations, responsive design, flexbox/grid layouts

---

## Bootstrap
### Basic Setup
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bootstrap Demo</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>
    <nav class="navbar navbar-expand-lg navbar-dark bg-primary">
        <div class="container">
            <a class="navbar-brand" href="#">My App</a>
        </div>
    </nav>
    
    <div class="container mt-5">
        <div class="row">
            <div class="col-md-6">
                <div class="card">
                    <div class="card-body">
                        <h5 class="card-title">Card Title</h5>
                        <p class="card-text">Quick Bootstrap card component.</p>
                        <button class="btn btn-primary">Action</button>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

### Use Cases
- Rapid prototyping, responsive grid system, pre-built UI components

---

## jQuery
### Basic Usage
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>jQuery Demo</title>
    <script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
</head>
<body>
    <button id="clickMe">Click Me</button>
    <p id="message"></p>

    <script>
        $(document).ready(function() {
            $('#clickMe').click(function() {
                $('#message').text('Button was clicked!').fadeIn();
            });

            // AJAX example
            $.ajax({
                url: 'https://api.example.com/data',
                method: 'GET',
                success: function(data) {
                    console.log('Data loaded:', data);
                },
                error: function(err) {
                    console.error('Error:', err);
                }
            });
        });
    </script>
</body>
</html>
```

### Use Cases
- DOM manipulation, event handling, AJAX requests, animations
