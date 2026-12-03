
export default {
  async fetch(request, env) {
    const html = `<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="FARUKEY CREATIVE - Professional graphic design, branding and printing services.">
<title>FARUKEY CREATIVE | Design & Printing</title>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  scroll-behavior: smooth;
}

body {
  font-family: Arial, sans-serif;
  background: #f7f9ff;
  color: #222;
  line-height: 1.6;
}

header {
  background: #000099;
  color: white;
  padding: 18px 7%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
}

.logo {
  font-size: 23px;
  font-weight: bold;
}

nav a {
  color: white;
  text-decoration: none;
  margin: 10px;
  font-weight: bold;
}

nav a:hover {
  color: #FF6600;
}

.hero {
  padding: 100px 7%;
  text-align: center;
  background: linear-gradient(135deg, #000099, #2525bd);
  color: white;
}

.hero h1 {
  font-size: clamp(32px, 6vw, 55px);
  margin-bottom: 15px;
}

.hero p {
  font-size: 18px;
  margin-bottom: 30px;
}

.btn {
  display: inline-block;
  background: #FF6600;
  color: white;
  padding: 14px 25px;
  border-radius: 6px;
  text-decoration: none;
  font-weight: bold;
}

.btn:hover {
  background: #e65c00;
}

section {
  padding: 65px 7%;
}

.section-title {
  text-align: center;
  color: #000099;
  font-size: 32px;
  margin-bottom: 35px;
}

.about {
  text-align: center;
  max-width: 850px;
  margin: auto;
}

.services {
  background: #eaf2ff;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 20px;
}

.card {
  background: white;
  padding: 28px 20px;
  text-align: center;
  border-radius: 12px;
  box-shadow: 0 4px 15px rgba(0,0,0,.07);
  transition: .3s;
}

.card:hover {
  transform: translateY(-6px);
}

.card h3 {
  color: #000099;
  margin-bottom: 10px;
}

.icon {
  font-size: 38px;
  margin-bottom: 12px;
}

.portfolio {
  text-align: center;
}

.portfolio-box {
  background: #e0eaff;
  border: 2px dashed #000099;
  padding: 45px 15px;
  border-radius: 10px;
}

.contact {
  background: #000099;
  color: white;
  text-align: center;
}

.contact .section-title {
  color: white;
}

.contact p {
  margin: 12px;
}

.contact a {
  color: white;
}

footer {
  background: #080820;
  color: white;
  padding: 22px;
  text-align: center;
}

footer span {
  color: #FF6600;
}

.whatsapp {
  position: fixed;
  bottom: 22px;
  right: 22px;
  background: #25D366;
  color: white;
  padding: 15px 20px;
  border-radius: 50px;
  text-decoration: none;
  font-weight: bold;
  box-shadow: 0 3px 12px rgba(0,0,0,.2);
}

@media(max-width:600px) {
  header {
    justify-content: center;
    gap: 12px;
  }
  nav {
    text-align: center;
  }
  nav a {
    display: inline-block;
    margin: 5px;
    font-size: 13px;
  }
}
</style>
</head>

<body>

<header>
  <div class="logo">FARUKEY CREATIVE</div>
  <nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#services">Services</a>
    <a href="#portfolio">Portfolio</a>
    <a href="#contact">Contact</a>
  </nav>
</header>

<section class="hero" id="home">
  <h1>Welcome to FARUKEY CREATIVE</h1>
  <p>Turning Your Ideas Into Beautiful Designs.</p>
  <p>Professional Graphic Design, Branding & Printing Services.</p>
  <a class="btn" href="https://wa.me/2347040408167">
    Get Started
  </a>
</section>

<section id="about">
  <h2 class="section-title">About Us</h2>
  <div class="about">
    <p>
      FARUKEY CREATIVE is a creative design and printing brand
      committed to delivering quality, professional and attractive
      designs. We help individuals and businesses bring their ideas
      to life through creativity and excellence.
    </p>
  </div>
</section>

<section class="services" id="services">
  <h2 class="section-title">Our Services</h2>

  <div class="grid">

    <div class="card">
      <div class="icon">🎨</div>
      <h3>Graphic Design</h3>
      <p>Creative and professional graphic designs for your brand.</p>
    </div>

    <div class="card">
      <div class="icon">🪧</div>
      <h3>Banner Design</h3>
      <p>Quality banners for business, events and promotions.</p>
    </div>

    <div class="card">
      <div class="icon">💳</div>
      <h3>Business Cards</h3>
      <p>Professional business cards that promote your brand.</p>
    </div>

    <div class="card">
      <div class="icon">🖨️</div>
      <h3>Printing</h3>
      <p>Reliable printing services with quality finishing.</p>
    </div>

    <div class="card">
      <div class="icon">📒</div>
      <h3>Jotters & Exercise Books</h3>
      <p>Custom branded jotters and exercise books.</p>
    </div>

    <div class="card">
      <div class="icon">🎁</div>
      <h3>Souvenirs</h3>
      <p>Customized souvenirs for events and celebrations.</p>
    </div>

    <div class="card">
      <div class="icon">🏢</div>
      <h3>Indoor & Outdoor Signs</h3>
      <p>Signage solutions for shops, offices and businesses.</p>
    </div>

    <div class="card">
      <div class="icon">📢</div>
      <h3>Roll-up & Monogram</h3>
      <p>Professional roll-up banners and custom monograms.</p>
    </div>

  </div>
</section>

<section class="portfolio" id="portfolio">
  <h2 class="section-title">Our Portfolio</h2>
  <div class="portfolio-box">
    <h3>Your Brand Deserves The Best!</h3>
    <p>Our creative work gallery will be updated with our latest projects.</p>
    <br>
    <a class="btn" href="https://www.instagram.com/FARUKEY_CREATIVE/">
      View Instagram
    </a>
  </div>
</section>

<section class="contact" id="contact">
  <h2 class="section-title">Contact Us</h2>
  <p>Let's create something amazing together.</p>
  <p>Phone / WhatsApp: 07040408167</p>
  <p>Instagram: @FARUKEY_CREATIVE</p>
  <p>Snapchat: FARUKEY4</p>
  <p>Email: FARUKEY.OFFICAIL@GMAIL.COM</p>
  <br>
  <a class="btn" href="https://wa.me/2347040408167">
    Chat With Us on WhatsApp
  </a>
</section>

<footer>
  <p>© 2026 <span>FARUKEY CREATIVE</span>. All Rights Reserved.</p>
  <p>Creativity • Quality • Excellence</p>
</footer>

<a class="whatsapp" href="https://wa.me/2347040408167">
  WhatsApp
</a>

</body>
</html>`;

    return new Response(html, {
      headers: {
        "content-type": "text/html;charset=UTF-8"
      }
    });
  }
};
