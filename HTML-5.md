<!DOCTYPE html>
<html lang="en">
<head>
  <!-- 
    The <meta charset> defines the character encoding.
    UTF-8 is recommended because it supports most languages and symbols.
  -->
  <meta charset="UTF-8">

  <!-- 
    The viewport meta tag is critical for responsive design.
    width=device-width → makes the page width match the device screen.
    initial-scale=1.0 → sets initial zoom level.
  -->
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <!-- 
    Description appears in search engine results.
    Keep it concise (~150 characters).
  -->
  <meta name="description" content="Example HTML5 boilerplate with best practices.">

  <!-- 
    Keywords (rarely used by search engines now, optional).
  -->
  <meta name="keywords" content="HTML5, boilerplate, tutorial, web development">

  <!-- 
    Author of the page (optional).
  -->
  <meta name="author" content="Your Name">

  <!-- 
    Page title: appears in the browser tab and search results.
  -->
  <title>My Website</title>

  <!-- 
    Link external CSS file (styles).
    rel="stylesheet" → tells browser it’s a CSS file.
    href → file path.
  -->
  <link rel="stylesheet" href="styles.css">

  <!-- 
    Favicon (icon in browser tab).
    Can be .ico, .png, or .svg.
  -->
  <link rel="icon" href="favicon.ico" type="image/x-icon">

  <!-- 
    Preload resources (optional, improves performance).
    Example: fonts, images, scripts.
  -->
  <!-- <link rel="preload" href="font.woff2" as="font" type="font/woff2" crossorigin> -->

  <!-- 
    JavaScript file.
    defer → loads script after HTML is parsed (best practice).
    async → loads script independently (good for analytics, not dependent on DOM).
  -->
  <script src="script.js" defer></script>
</head>
<body>
  <!-- 
    Visible page content goes here.
  -->
  <header>
    <h1>Welcome to My Website</h1>
    <nav>
      <ul>
        <li><a href="#">Home</a></li>
        <li><a href="#">About</a></li>
        <li><a href="#">Contact</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <section>
      <h2>About</h2>
      <p>This is an example HTML5 boilerplate with comments.</p>
    </section>
  </main>

  <footer>
    <p>&copy; 2025 My Website</p>
  </footer>
</body>
</html>
