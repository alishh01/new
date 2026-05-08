<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Sample School Website</title>
  <!-- Internal CSS for simplicity and clarity -->
  <style>
    /* Reset default margin and padding for consistency across browsers */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Segoe UI', Arial, sans-serif;
      background-color: #f9fbfc;
      color: #222;
      line-height: 1.6;
    }

    /* Header styling */
    header {
      background: #2057c9;
      color: #fff;
      padding: 20px 0 10px 0;
      text-align: center;
    }

    header h1 {
      margin-bottom: 10px;
      letter-spacing: 2px;
    }

    /* Navigation menu */
    nav {
      margin: 10px 0;
    }
    nav a {
      color: #fff;
      text-decoration: none;
      margin: 0 15px;
      font-weight: 500;
      padding: 8px 12px;
      border-radius: 4px;
      transition: background 0.2s, color 0.2s;
    }
    nav a:hover {
      background: #fff;
      color: #2057c9;
    }

    /* Main content area */
    main {
      max-width: 900px;
      margin: 30px auto;
      padding: 20px;
      background: #fff;
      border-radius: 10px;
      box-shadow: 0 4px 16px rgba(32,87,201,0.06);
    }

    section {
      margin-bottom: 40px;
    }

    /* Banner image styling */
    .banner {
      width: 100%;
      max-height: 230px;
      object-fit: cover;
      border-radius: 8px;
      margin-bottom: 18px;
    }

    /* Section headings */
    h2 {
      color: #2057c9;
      margin-bottom: 8px;
      margin-top: 0;
    }
    /* Courses list */
    .courses-list {
      display: flex;
      flex-wrap: wrap;
      gap: 20px;
      margin-top: 16px;
    }
    .course-card {
      flex: 1 1 250px;
      background: #f3f7fd;
      padding: 18px 16px;
      border-radius: 8px;
      min-width: 230px;
      box-shadow: 0 2px 8px rgba(32,87,201,0.03);
      transition: box-shadow 0.2s;
    }
    .course-card:hover {
      box-shadow: 0 6px 16px rgba(32,87,201,0.12);
    }
    .course-title {
      color: #2057c9;
      font-weight: bold;
      margin-bottom: 8px;
    }

    /* Contact Form */
    .contact-form {
      max-width: 400px;
      margin: 0 auto;
    }
    .form-group {
      margin-bottom: 14px;
    }
    .form-group label {
      display: block;
      margin-bottom: 4px;
      font-weight: 500;
    }
    .form-group input,
    .form-group textarea {
      width: 100%;
      padding: 8px;
      border: 1px solid #b0c6ea;
      border-radius: 5px;
      font-size: 1rem;
      transition: border 0.2s;
    }
    .form-group input:focus,
    .form-group textarea:focus {
      border: 1.5px solid #2057c9;
      outline: none;
    }
    .btn {
      background: #2057c9;
      color: #fff;
      border: none;
      padding: 10px 18px;
      border-radius: 5px;
      cursor: pointer;
      font-size: 1rem;
      transition: background 0.2s, box-shadow 0.2s;
      margin-top: 8px;
    }
    .btn:hover {
      background: #183f91;
      box-shadow: 0 2px 8px rgba(32,87,201,0.09);
    }
    /* Interactive feature button */
    .welcome-btn {
      display: block;
      margin: 20px auto 0 auto;
      background: #39a2ff;
      color: #fff;
      border: none;
      padding: 8px 16px;
      border-radius: 20px;
      font-size: 1rem;
      cursor: pointer;
      box-shadow: 0 2px 8px rgba(41,162,255,0.1);
      transition: background 0.2s;
    }
    .welcome-btn:hover {
      background: #2057c9;
    }
    .welcome-message {
      color: #2057c9;
      text-align: center;
      font-weight: bold;
      font-size: 1.1rem;
      margin-top: 16px;
      display: none;
    }

    /* Responsive design for mobile screens */
    @media (max-width: 700px) {
      main {
        padding: 12px;
      }
      .courses-list {
        flex-direction: column;
        gap: 16px;
      }
      header h1 {
        font-size: 1.5rem;
      }
      nav a {
        margin: 0 7px;
        font-size: 1rem;
      }
    }
    @media (max-width: 400px) {
      header h1 {
        font-size: 1.1rem;
      }
      main {
        margin: 0;
        border-radius: 0;
      }
    }
  </style>
</head>
<body>

  <!-- Header with navigation menu -->
  <header>
    <h1>Bright Future High School</h1>
    <nav>
      <!-- Navigation links scroll to sections using anchors -->
      <a href="#home">Home</a>
      <a href="#about">About</a>
      <a href="#courses">Courses</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <!-- Main content with all sections -->
  <main>
    <!-- Home Section -->
    <section id="home">
      <img class="banner" src="https://images.unsplash.com/photo-1503676382389-4809596d5290?auto=format&fit=crop&w=900&q=80" alt="School Banner">
      <h2>Welcome to Bright Future High School</h2>
      <p>
        We inspire and empower students to become lifelong learners and responsible global citizens. Join us to begin your journey to excellence!
      </p>
      <!-- Interactive Feature: Button to show a welcome message using JavaScript -->
      <button class="welcome-btn" type="button" onclick="showWelcomeMessage()">Click me!</button>
      <div class="welcome-message" id="welcomeMsg">Welcome to our school!</div>
    </section>
    
    <!-- About Section -->
    <section id="about">
      <h2>About Us</h2>
      <p>
        Established in 1995, Bright Future High School is dedicated to academic excellence, character development, and holistic education. 
        Our experienced faculty and staff foster a nurturing environment where every student can thrive in academics, arts, and athletics.
      </p>
    </section>
    
    <!-- Courses Section -->
    <section id="courses">
      <h2>Our Courses</h2>
      <div class="courses-list">
        <div class="course-card">
          <div class="course-title">Mathematics</div>
          <div>Develop critical thinking and problem-solving skills with our comprehensive mathematics curriculum.</div>
        </div>
        <div class="course-card">
          <div class="course-title">Science & Technology</div>
          <div>Explore biology, physics, chemistry, and computer basics in our state-of-the-art laboratories.</div>
        </div>
        <div class="course-card">
          <div class="course-title">Arts & Humanities</div>
          <div>
            Broaden your horizons with literature, history, painting, and music under the guidance of passionate mentors.
          </div>
        </div>
      </div>
    </section>
    
    <!-- Contact Section -->
    <section id="contact">
      <h2>Contact Us</h2>
      <p>Have questions? Fill out the form below, and we'll get back to you soon!</p>
      <!-- Contact Form -->
      <form class="contact-form" id="contactForm" onsubmit="return validateForm(event)">
        <div class="form-group">
          <label for="name">Name<span style="color:#c00">*</span></label>
          <input type="text" id="name" name="name" required placeholder="Your name" />
        </div>
        <div class="form-group">
          <label for="email">Email<span style="color:#c00">*</span></label>
          <input type="email" id="email" name="email" required placeholder="you@example.com" />
        </div>
        <div class="form-group">
          <label for="message">Message<span style="color:#c00">*</span></label>
          <textarea id="message" name="message" rows="4" required placeholder="Type your message here"></textarea>
        </div>
        <button class="btn" type="submit">Send Message</button>
      </form>
    </section>
  </main>

  <!-- Internal JavaScript for interactivity and form validation -->
  <script>
    // Smoothly show a welcome message when the interactive button is clicked
    function showWelcomeMessage() {
      const msgDiv = document.getElementById('welcomeMsg');
      msgDiv.style.display = 'block';
    }

    // Contact form validation function
    function validateForm(event) {
      // Prevent the default form submission for validation
      event.preventDefault();

      // Get form fields
      const name = document.getElementById('name').value.trim();
      const email = document.getElementById('email').value.trim();
      const message = document.getElementById('message').value.trim();

      // Simple regex for basic email validation
      const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

      // Check for empty fields and valid email, display alerts if needed
      if (name === '' || email === '' || message === '') {
        alert('Please fill in all fields.');
        return false;
      }
      if (!emailPattern.test(email)) {
        alert('Please enter a valid email address.');
        return false;
      }

      // Show alert for successful submission (would send data to server in real-world app)
      alert('Thank you for contacting us, ' + name + "! We'll respond soon.");
      // Optionally reset the form
      document.getElementById('contactForm').reset();
      return false;  // Prevents actual form submission (for demo purposes)
    }

    // Optional: Smooth scroll for navigation links (for a better user experience)
    // This block is not strictly required, but adds a nice touch for single-page navigation.
    document.querySelectorAll('nav a[href^="#"]').forEach(anchor => {
      anchor.addEventListener('click', function (e) {
        // Prevent instant jump
        e.preventDefault();
        // Scroll to the section smoothly
        document.querySelector(this.getAttribute('href')).scrollIntoView({
          behavior: 'smooth'
        });
      });
    });
  </script>
</body>
</html>
