# AyuDev
portfolio-website 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Modern IT Specialist Portfolio</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">
<style>
* { margin:0; padding:0; box-sizing:border-box; }
body { font-family:'Inter',sans-serif; background:#0b1220; color:#e2e8f0; }

header {
  min-height:100vh;
  display:flex;
  flex-direction:column;
  justify-content:center;
  align-items:center;
  text-align:center;
  background:linear-gradient(135deg,#0f172a,#1e293b);
}

header h1 { font-size:3rem; margin-bottom:10px; }
header p { opacity:0.8; }

.btn {
  margin-top:20px;
  padding:12px 24px;
  border:none;
  border-radius:30px;
  background:#38bdf8;
  color:#000;
  cursor:pointer;
  transition:0.3s;
}
.btn:hover { transform:scale(1.05); }

section { padding:80px 20px; max-width:1100px; margin:auto; }

h2 { margin-bottom:30px; font-size:2rem; }

.grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(250px,1fr)); gap:20px; }

.card {
  background:#1e293b;
  padding:20px;
  border-radius:20px;
  transition:0.3s;
  opacity:0;
  transform:translateY(40px);
}
.card.visible {
  opacity:1;
  transform:translateY(0);
}
.card:hover { transform:translateY(-5px); }

.gallery img {
  width:100%;
  border-radius:15px;
}

.testimonial {
  font-style:italic;
  opacity:0.9;
}

.stats {
  display:flex;
  justify-content:space-around;
  flex-wrap:wrap;
  text-align:center;
}
.stat h3 { font-size:2rem; color:#38bdf8; }

input, textarea {
  width:100%;
  padding:10px;
  margin:10px 0;
  border-radius:10px;
  border:none;
}

footer {
  text-align:center;
  padding:30px;
  background:#020617;
}

.whatsapp {
  position:fixed;
  bottom:20px;
  right:20px;
  background:#25D366;
  color:#fff;
  padding:15px;
  border-radius:50%;
  text-decoration:none;
  font-size:20px;
}
</style>
</head>
<body>

<header>
  <h1>IT Specialist & VA</h1>
  <p>Helping businesses automate, scale, and succeed online</p>
  <button class="btn" onclick="scrollToSection('contact')">Hire Me</button>
</header>

<section>
  <h2>Stats</h2>
  <div class="stats">
    <div class="stat"><h3>10+</h3><p>Years Digital Commerce</p></div>
    <div class="stat"><h3>8</h3><p>Years VA Experience</p></div>
    <div class="stat"><h3>100+</h3><p>Clients Assisted</p></div>
  </div>
</section>

<section>
  <h2>About Me</h2>
  <div class="card">
    <p>Experienced IT Specialist with 8+ years as a Virtual Assistant, 2 years running Virtupro.ph, and over a decade in digital commerce. I specialize in automation, tech support, and business growth solutions.</p>
  </div>
</section>

<section>
  <h2>Projects</h2>
  <div class="grid gallery">
    <div class="card"><img src="https://via.placeholder.com/400x250"><p>Automation System</p></div>
    <div class="card"><img src="https://via.placeholder.com/400x250"><p>E-commerce Store Setup</p></div>
    <div class="card"><img src="https://via.placeholder.com/400x250"><p>Client Dashboard</p></div>
  </div>
</section>

<section>
  <h2>Testimonials</h2>
  <div class="grid">
    <div class="card testimonial">"Highly reliable and skilled VA. Helped scale our business."</div>
    <div class="card testimonial">"Excellent IT support and automation solutions."</div>
  </div>
</section>

<section id="contact">
  <h2>Hire Me</h2>
  <div class="card">
    <p>Email: your@email.com</p>
    <p>Website: www.virtupro.ph</p>

    <h3>Send Message</h3>
    <form>
      <input type="text" placeholder="Your Name" required>
      <input type="email" placeholder="Your Email" required>
      <textarea rows="4" placeholder="Your Message"></textarea>
      <button class="btn" type="submit">Send</button>
    </form>

    <br>
    <a href="#" class="btn">Download Resume</a>
  </div>
</section>

<footer>
  <p>© 2026 Portfolio</p>
</footer>

<a href="https://wa.me/" class="whatsapp">💬</a>

<script>
const cards = document.querySelectorAll('.card');

const observer = new IntersectionObserver(entries => {
  entries.forEach(entry => {
    if(entry.isIntersecting){
      entry.target.classList.add('visible');
    }
  });
});

cards.forEach(card => observer.observe(card));

function scrollToSection(id) {
  document.getElementById(id).scrollIntoView({ behavior: 'smooth' });
}
</script>

</body>
</html>
