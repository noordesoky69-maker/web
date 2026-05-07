# web# Personal Portfolio Website Project

## index.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Nourhaan Portfolio</title>

  <link rel="stylesheet" href="style.css" />

  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

  <script src="https://kit.fontawesome.com/a076d05399.js" crossorigin="anonymous"></script>
</head>
<body>

  <!-- Navbar -->
  <header>
    <nav class="navbar">
      <h2 class="logo">Nourhaan</h2>

      <ul class="nav-links">
        <li><a href="#home">Home</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#skills">Skills</a></li>
        <li><a href="#projects">Projects</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>
  </header>

  <!-- Hero Section -->
  <section class="hero" id="home">
    <div class="hero-content">
      <h1>Hello, I'm Nourhaan</h1>
      <h3>AI Student & Frontend Developer</h3>
      <p>
        Passionate about web development, UI design,
        and building modern responsive websites.
      </p>

      <button id="cv-btn">Download CV</button>
    </div>
  </section>

  <!-- About Section -->
  <section class="about" id="about">
    <h2 class="section-title">About Me</h2>

    <div class="about-container">
      <div class="about-text">
        <p>
          I am an Artificial Intelligence student at Badr University.
          I enjoy creating beautiful and responsive websites using
          HTML, CSS, and JavaScript.
        </p>

        <p>
          My goal is to become a professional Frontend Developer
          and build modern web applications.
        </p>
      </div>
    </div>
  </section>

  <!-- Skills Section -->
  <section class="skills" id="skills">
    <h2 class="section-title">My Skills</h2>

    <div class="skills-container">
      <div class="skill-card">
        <h3>HTML</h3>
      </div>

      <div class="skill-card">
        <h3>CSS</h3>
      </div>

      <div class="skill-card">
        <h3>JavaScript</h3>
      </div>

      <div class="skill-card">
        <h3>Python</h3>
      </div>

      <div class="skill-card">
        <h3>Responsive Design</h3>
      </div>

      <div class="skill-card">
        <h3>UI/UX</h3>
      </div>
    </div>
  </section>

  <!-- Projects Section -->
  <section class="projects" id="projects">
    <h2 class="section-title">Projects</h2>

    <div class="projects-container">

      <div class="project-card">
        <h3>Weather App</h3>
        <p>
          A weather application using API integration.
        </p>

        <button>GitHub</button>
      </div>

      <div class="project-card">
        <h3>Portfolio Website</h3>
        <p>
          Responsive personal portfolio website.
        </p>

        <button>GitHub</button>
      </div>

      <div class="project-card">
        <h3>Dashboard</h3>
        <p>
          Interactive data visualization dashboard.
        </p>

        <button>GitHub</button>
      </div>

    </div>
  </section>

  <!-- Contact Section -->
  <section class="contact" id="contact">
    <h2 class="section-title">Contact Me</h2>

    <form class="contact-form">
      <input type="text" placeholder="Your Name" required>

      <input type="email" placeholder="Your Email" required>

      <textarea rows="6" placeholder="Your Message"></textarea>

      <button type="submit">Send Message</button>
    </form>
  </section>

  <!-- Footer -->
  <footer>
    <p>© 2026 Nourhaan Portfolio | All Rights Reserved</p>
  </footer>

  <script src="script.js"></script>
</body>
</html>
```

---

# style.css

```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Poppins', sans-serif;
  background-color: #f5f7fa;
  color: #222;
}

html {
  scroll-behavior: smooth;
}

/* Navbar */
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 10%;
  background-color: #0f172a;
  position: sticky;
  top: 0;
  z-index: 1000;
}

.logo {
  color: white;
  font-size: 28px;
}

.nav-links {
  display: flex;
  list-style: none;
}

.nav-links li {
  margin-left: 20px;
}

.nav-links a {
  text-decoration: none;
  color: white;
  font-weight: 500;
  transition: 0.3s;
}

.nav-links a:hover {
  color: #38bdf8;
}

/* Hero Section */
.hero {
  height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
  background: linear-gradient(to right, #2563eb, #7c3aed);
  color: white;
  padding: 20px;
}

.hero-content h1 {
  font-size: 55px;
  margin-bottom: 10px;
}

.hero-content h3 {
  font-size: 28px;
  margin-bottom: 15px;
}

.hero-content p {
  max-width: 600px;
  margin: auto;
  line-height: 1.8;
}

.hero-content button {
  margin-top: 25px;
  padding: 12px 30px;
  border: none;
  border-radius: 30px;
  background-color: white;
  color: #2563eb;
  font-size: 16px;
  cursor: pointer;
  transition: 0.3s;
}

.hero-content button:hover {
  transform: scale(1.05);
}

/* Sections */
section {
  padding: 80px 10%;
}

.section-title {
  text-align: center;
  margin-bottom: 50px;
  font-size: 40px;
  color: #111827;
}

/* About */
.about-text {
  max-width: 800px;
  margin: auto;
  text-align: center;
  line-height: 2;
  font-size: 18px;
}

/* Skills */
.skills-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 20px;
}

.skill-card {
  background-color: white;
  padding: 40px;
  border-radius: 15px;
  text-align: center;
  box-shadow: 0 4px 15px rgba(0,0,0,0.1);
  transition: 0.3s;
}

.skill-card:hover {
  transform: translateY(-10px);
}

/* Projects */
.projects-container {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 25px;
}

.project-card {
  background-color: white;
  padding: 30px;
  border-radius: 15px;
  box-shadow: 0 4px 15px rgba(0,0,0,0.1);
  transition: 0.3s;
}

.project-card:hover {
  transform: translateY(-10px);
}

.project-card h3 {
  margin-bottom: 15px;
}

.project-card p {
  line-height: 1.8;
  margin-bottom: 20px;
}

.project-card button {
  padding: 10px 20px;
  border: none;
  background-color: #2563eb;
  color: white;
  border-radius: 10px;
  cursor: pointer;
}

/* Contact */
.contact-form {
  max-width: 700px;
  margin: auto;
  display: flex;
  flex-direction: column;
}

.contact-form input,
.contact-form textarea {
  margin-bottom: 20px;
  padding: 15px;
  border-radius: 10px;
  border: 1px solid #ccc;
  font-size: 16px;
}

.contact-form button {
  padding: 15px;
  border: none;
  background-color: #2563eb;
  color: white;
  font-size: 16px;
  border-radius: 10px;
  cursor: pointer;
}

/* Footer */
footer {
  text-align: center;
  padding: 25px;
  background-color: #0f172a;
  color: white;
}

/* Responsive */
@media (max-width: 768px) {

  .navbar {
    flex-direction: column;
  }

  .nav-links {
    margin-top: 15px;
  }

  .hero-content h1 {
    font-size: 38px;
  }

  .hero-content h3 {
    font-size: 22px;
  }

  .section-title {
    font-size: 30px;
  }
}
```

---

# script.js

```javascript
const cvBtn = document.getElementById("cv-btn");

cvBtn.addEventListener("click", () => {
  alert("CV Download Started!");
});

const form = document.querySelector(".contact-form");

form.addEventListener("submit", (e) => {
  e.preventDefault();

  alert("Message Sent Successfully!");

  form.reset();
});
```

---

