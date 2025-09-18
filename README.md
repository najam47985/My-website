<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My First Website - SEO Friendly</title>
  <meta name="description" content="This is my first website. It’s SEO-friendly, responsive, and designed to rank on Google.">
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <!-- Header -->
  <header>
    <nav>
      <h1>My Website</h1>
      <ul>
        <li><a href="#about">About</a></li>
        <li><a href="#services">Services</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>
  </header>

  <!-- Hero Section -->
  <section class="hero">
    <h2>Welcome to My Website</h2>
    <p>This is a simple SEO-friendly website created with HTML & CSS.</p>
  </section>

  <!-- About Section -->
  <section id="about">
    <h2>About Me</h2>
    <p>I am learning how to build websites and make them rank on Google.</p>
  </section>

  <!-- Services Section -->
  <section id="services">
    <h2>My Services</h2>
    <ul>
      <li>Web Design</li>
      <li>SEO Optimization</li>
      <li>Content Writing</li>
    </ul>
  </section>

  <!-- Contact Section -->
  <section id="contact">
    <h2>Contact Me</h2>
    <p>Email: myemail@example.com</p>
  </section>

  <!-- Footer -->
  <footer>
    <p>© 2025 My Website | All Rights Reserved</p>
  </footer>
</body>
</html>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: Arial, sans-serif;
}

body {
  line-height: 1.6;
}

header {
  background: #222;
  color: #fff;
  padding: 1rem;
}

header nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

header ul {
  list-style: none;
  display: flex;
}

header ul li {
  margin-left: 20px;
}

header ul li a {
  color: white;
  text-decoration: none;
}

.hero {
  background: #f4f4f4;
  padding: 50px;
  text-align: center;
}

section {
  padding: 20px;
  margin: 20px;
}

footer {
  background: #222;
  color: #fff;
  text-align: center;
  padding: 10px;
  margin-top: 20px;
}
