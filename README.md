# Ex02 Commercial Website
## Date:21/11/26

## AIM
To create a commercial website using CSS Flexbox.

## ALGORITHM
### STEP 1
Create an HTML file (index.html)

### STEP 2
Create a CSS file (style.css)

### STEP 3
Include a navigation bar with links to different sections.

### STEP 4
Add structured sections for Homepage, Products / Services, About Us, Contact Details and User Account.

### STEP 5
Include social media links at the footer with copyright information.

### STEP 6
Define global styles for fonts, colors, and layout.

### STEP 7
Style the header, navigation bar, and sections.

### STEP 8
Use Flexbox for layout design.

### STEP 9
Add hover effects and transitions for interactivity.

### STEP 10
Add Images and Media.

### STEP 11
Use optimized images for a professional look.

### STEP 12
Open the HTML file in a browser to check layout and functionality.

### STEP 13
Fix styling issues and refine content placement.

### STEP 14
Deploy the website.

### STEP 15
Upload to GitHub Pages for free hosting.

## PROGRAM

### HTML CODE:
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>The One</title>

  <!-- Google Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Sora:wght@400;600;700;800&family=Space+Grotesk:wght@500;700&display=swap" rel="stylesheet">

  <!-- External CSS -->
  <link rel="stylesheet" href="styles.css">
</head>

<body>
  <div class="page">

    <!-- Header -->
    <header class="site-header">
      <div class="header-inner container">

        <div class="brand">
          <div class="brand-mark">1</div>
          <div class="brand-text">THE ONE<span class="brand-dot">.</span></div>
        </div>

        <nav class="site-nav">
          <a href="#">Home</a>
          <a href="#">Shop</a>
          <a href="#">About</a>
          <a href="#">Contact</a>
          <a href="#" class="nav-cta">Buy Now</a>
        </nav>

      </div>
    </header>

    <!-- Content -->
    <main class="container">
      <h1>Welcome to The One</h1>
      <p>Your premium store experience.</p>
    </main>

  </div>
</body>
</html>
```

### CSS CODE :
```
:root {
  --bg: #0b0e14;
  --bg-alt: #10141d;
  --surface: #161b26;
  --border: rgba(237, 239, 243, 0.08);

  --text: #edeff3;
  --text-mute: #9aa3b2;

  --accent: #e3b341;
  --accent-soft: #f2cf7a;
  --accent-ink: #221a06;

  --radius-m: 14px;

  --font-display: "Space Grotesk", "Sora", sans-serif;
  --font-body: "Sora", system-ui, sans-serif;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  background: var(--bg);
  color: var(--text);
  font-family: var(--font-body);
}

/* Layout */
.container {
  max-width: 1160px;
  margin: auto;
  padding: 20px;
}

/* Header */
.site-header {
  position: sticky;
  top: 0;
  background: rgba(11, 14, 20, 0.9);
  border-bottom: 1px solid var(--border);
}

.header-inner {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

/* Brand */
.brand {
  display: flex;
  align-items: center;
  gap: 10px;
}

.brand-mark {
  width: 34px;
  height: 34px;
  display: grid;
  place-items: center;
  border-radius: 50%;
  background: linear-gradient(155deg, var(--accent-soft), var(--accent));
  color: var(--accent-ink);
  font-weight: bold;
}

.brand-text {
  font-weight: bold;
}

.brand-dot {
  color: var(--accent);
}

/* Navigation */
.site-nav {
  display: flex;
  gap: 20px;
}

.site-nav a {
  color: var(--text-mute);
  text-decoration: none;
  transition: 0.2s;
}

.site-nav a:hover {
  color: var(--text);
}

/* Button */
.nav-cta {
  background: var(--accent);
  color: var(--accent-ink);
  padding: 8px 16px;
  border-radius: 20px;
}
```
## OUTPUT

<img width="1886" height="1088" alt="image" src="https://github.com/user-attachments/assets/a09ae3e4-ca16-4310-acdd-5dc1b03bc901" />

<img width="1865" height="1091" alt="image" src="https://github.com/user-attachments/assets/ba9c12ba-dedc-48fc-b44e-b084771737d1" />

<img width="1765" height="1088" alt="image" src="https://github.com/user-attachments/assets/1072a315-de5a-4a66-a17c-10ac89310cdf" />

## RESULT
The program for creating commercial website using CSS Flexbox is executed successfully.
