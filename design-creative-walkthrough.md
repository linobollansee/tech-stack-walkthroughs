# Design & Creative Tools Walkthrough

## Adobe Photoshop
### Basic Operations
**Opening & Saving:**
- File → Open (Ctrl+O)
- File → Save (Ctrl+S)
- File → Save As → PSD/PNG/JPG

**Layers:**
- Create new layer: Layer → New → Layer (Ctrl+Shift+N)
- Duplicate layer: Ctrl+J
- Merge layers: Ctrl+E
- Flatten image: Layer → Flatten Image

**Selection Tools:**
- Rectangular Marquee Tool (M)
- Lasso Tool (L)
- Magic Wand Tool (W)
- Quick Selection Tool (W)
- Select → Select and Mask for refining

**Basic Adjustments:**
- Image → Adjustments → Brightness/Contrast
- Image → Adjustments → Hue/Saturation (Ctrl+U)
- Image → Adjustments → Levels (Ctrl+L)
- Image → Adjustments → Curves (Ctrl+M)

### Common Tasks

**Remove Background:**
1. Select subject with Quick Selection Tool
2. Select → Select and Mask
3. Refine edges
4. Output to: New Layer with Layer Mask
5. Delete original background layer

**Resize Image:**
1. Image → Image Size (Alt+Ctrl+I)
2. Set new dimensions
3. Check "Constrain Proportions"
4. Choose resampling method

**Create Text:**
1. Select Type Tool (T)
2. Click and type
3. Adjust font, size, color in top bar
4. Transform with Ctrl+T

**Apply Filters:**
- Filter → Blur → Gaussian Blur
- Filter → Sharpen → Unsharp Mask
- Filter → Stylize → Oil Paint
- Filter → Neural Filters (AI-powered)

### Automation with Actions
```
Window → Actions
Click "Create new action"
Record your steps
Stop recording
Play action on other images
```

### Use Cases
- Photo editing, retouching, compositing
- Web graphics, social media images
- Digital art, mockups, UI design

---

## Adobe Dreamweaver
### Creating a Website
**New HTML Page:**
1. File → New → HTML
2. Design view or Code view
3. Insert → HTML elements
4. Format with CSS

**Basic Page Structure:**
```html
<!DOCTYPE html>
<html>
<head>
    <title>My Page</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <div id="container">
        <header>
            <h1>Welcome</h1>
        </header>
        <nav>
            <ul>
                <li><a href="index.html">Home</a></li>
                <li><a href="about.html">About</a></li>
            </ul>
        </nav>
        <main>
            <p>Content goes here</p>
        </main>
        <footer>
            <p>&copy; 2025 My Website</p>
        </footer>
    </div>
</body>
</html>
```

**CSS Styling:**
- Window → CSS Designer
- Create new stylesheet
- Add selectors and properties
- Preview in Live View

**Site Management:**
1. Site → New Site
2. Define local folder
3. Set up remote server (FTP/SFTP)
4. Put files to upload

### Use Cases
- Visual web design, HTML/CSS editing
- Site management, FTP deployment
- Responsive design, code editor

---

## Adobe Acrobat Reader
### Basic Operations
**Opening & Navigation:**
- File → Open
- Page navigation: arrow keys or thumbnails
- Zoom: Ctrl+Plus/Minus
- Fit to page: Ctrl+0

**Annotations:**
- Comment → Add Sticky Note
- Comment → Highlight Text
- Comment → Draw tools
- Tools → Fill & Sign for forms

**PDF Management:**
- Organize Pages: Tools → Organize Pages
- Combine Files: Tools → Combine Files
- Split PDF: Tools → Organize Pages → Split
- Extract Pages: Select pages → right-click → Extract

**Filling Forms:**
1. Open PDF form
2. Click in form fields to type
3. Tools → Fill & Sign for signature
4. File → Save

**Search:**
- Ctrl+F for basic search
- Edit → Advanced Search (Shift+Ctrl+F)
- Search across multiple PDFs

### Use Cases
- Viewing PDFs, annotating documents
- Filling forms, adding signatures
- Basic PDF manipulation

---

## Adobe Fonts
### Using Adobe Fonts
**In Desktop Apps:**
1. Browse fonts at fonts.adobe.com
2. Click "Activate" on desired fonts
3. Fonts automatically sync to Creative Cloud
4. Available in Photoshop, Illustrator, etc.

**In Web Projects:**
```html
<!-- Add to HTML -->
<link rel="stylesheet" href="https://use.typekit.net/xxxxxx.css">

<!-- Use in CSS -->
body {
    font-family: 'Open Sans', sans-serif;
}

h1 {
    font-family: 'Playfair Display', serif;
}
```

**Creating Web Project:**
1. Log in to fonts.adobe.com
2. Create Web Project
3. Add fonts to project
4. Copy embed code
5. Paste in HTML `<head>`

### CSS Example
```css
@import url("https://use.typekit.net/xxxxxx.css");

.title {
    font-family: 'Bebas Neue', sans-serif;
    font-weight: 700;
    font-size: 48px;
}

.body-text {
    font-family: 'Source Sans Pro', sans-serif;
    font-weight: 400;
    line-height: 1.6;
}
```

### Use Cases
- High-quality fonts for design projects
- Web fonts for websites
- Synced across Adobe Creative Cloud

---

## GIMP (GNU Image Manipulation Program)
### Basic Operations
**Opening & Saving:**
- File → Open (Ctrl+O)
- File → Export As (Shift+Ctrl+E) for PNG/JPG
- File → Save As for XCF (GIMP format)

**Layers:**
- Layer → New Layer
- Right-click layer → Duplicate Layer
- Layer → Merge Down
- Image → Flatten Image

**Selection Tools:**
- Rectangle Select (R)
- Ellipse Select (E)
- Free Select (Lasso) (F)
- Fuzzy Select (Magic Wand) (U)
- Select by Color (Shift+O)
- Foreground Select (for complex selections)

### Common Tasks

**Resize Image:**
```
Image → Scale Image
Set new width/height
Choose interpolation: Cubic (best quality)
Click Scale
```

**Crop Image:**
```
Select Crop Tool (Shift+C)
Drag selection area
Press Enter
```

**Remove Background:**
```
Select → By Color
Click background
Delete or Edit → Clear
Layer → Transparency → Add Alpha Channel (if needed)
Export as PNG to preserve transparency
```

**Adjust Colors:**
```
Colors → Brightness-Contrast
Colors → Hue-Saturation
Colors → Curves
Colors → Levels
Colors → Color Balance
```

**Filters:**
```
Filters → Blur → Gaussian Blur
Filters → Enhance → Sharpen (Unsharp Mask)
Filters → Artistic → Oil Painting
Filters → Light and Shadow → Drop Shadow
```

### Text Tool
```
Select Text Tool (T)
Click on image
Type text
Adjust font, size, color in Tool Options
Layer → Text to Path (for text effects)
```

### Batch Processing (Script-Fu)
```
Filters → Batch Process
Or use command line:
gimp -i -b '(batch-process "*.jpg" "resize" 800 600)' -b '(gimp-quit 0)'
```

### Python Scripting
```python
# Example GIMP Python-Fu script
from gimpfu import *

def resize_image(image, drawable, new_width, new_height):
    pdb.gimp_image_scale(image, new_width, new_height)
    pdb.gimp_displays_flush()

register(
    "python_fu_resize",
    "Resize Image",
    "Resize the current image",
    "Author", "Copyright", "2025",
    "<Image>/Filters/Custom/Resize",
    "*",
    [
        (PF_INT, "width", "New Width", 800),
        (PF_INT, "height", "New Height", 600)
    ],
    [],
    resize_image
)

main()
```

### Keyboard Shortcuts
```
Ctrl+Z: Undo
Ctrl+Y: Redo
Ctrl+L: Levels
Ctrl+M: Curves
Ctrl+C: Copy
Ctrl+V: Paste
Ctrl+Shift+V: Paste as new layer
M: Move tool
R: Rectangle select
E: Ellipse select
F: Free select
X: Swap foreground/background colors
```

### Use Cases
- Free alternative to Photoshop
- Photo retouching, image manipulation
- Graphic design, web graphics
- Batch processing, scripting
- Cross-platform (Windows, Mac, Linux)
