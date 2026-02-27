```
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sharif Elaraby | North Jersey Luxury Real Estate</title>

<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700&family=Montserrat:wght@300;400;600&display=swap" rel="stylesheet">

<style>
* { margin:0; padding:0; box-sizing:border-box; }

body {
    font-family: 'Montserrat', sans-serif;
    background:#0b0b0b;
    color:#fff;
    scroll-behavior:smooth;
}

h1,h2,h3 {
    font-family:'Playfair Display', serif;
}

.gold { color:#C6A75E; }

nav {
    position:fixed;
    width:100%;
    background:rgba(0,0,0,0.85);
    padding:15px 40px;
    display:flex;
    justify-content:space-between;
    align-items:center;
    z-index:1000;
}

nav a {
    color:#C6A75E;
    text-decoration:none;
    margin-left:20px;
    font-weight:600;
}

.hero {
    height:100vh;
    position:relative;
    display:flex;
    justify-content:center;
    align-items:center;
    text-align:center;
    overflow:hidden;
}

.hero video {
    position:absolute;
    width:100%;
    height:100%;
    object-fit:cover;
    z-index:-1;
}

.hero-content h1 {
    font-size:60px;
    letter-spacing:2px;
}

.hero-content p {
    margin:20px 0;
    font-size:20px;
}

.btn {
    display:inline-block;
    padding:14px 30px;
    border:2px solid #C6A75E;
    color:#C6A75E;
    text-decoration:none;
    margin:10px;
    transition:0.4s ease;
}

.btn:hover {
    background:#C6A75E;
    color:#000;
    transform:scale(1.05);
}

section {
    padding:100px 10%;
}

.section-dark { background:#111; }
.section-light { background:#151515; }

.services, .areas {
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:30px;
    margin-top:40px;
}

.card {
    background:#1c1c1c;
    padding:30px;
    border:1px solid #222;
    transition:0.4s;
}

.card:hover {
    border-color:#C6A75E;
    transform:translateY(-5px);
}

.headshot {
    width:250px;
    border:3px solid #C6A75E;
    border-radius:8px;
    margin-top:30px;
}

form input, form textarea {
    width:100%;
    padding:12px;
    margin-bottom:15px;
    background:#1c1c1c;
    border:1px solid #333;
    color:#fff;
}

form button {
    width:100%;
    padding:14px;
    background:#C6A75E;
    border:none;
    font-weight:600;
    cursor:pointer;
}

form button:hover {
    opacity:0.85;
}

footer {
    background:#000;
    padding:40px;
    text-align:center;
    border-top:1px solid #222;
}

.social a {
    color:#C6A75E;
    margin:0 10px;
    text-decoration:none;
    font-size:18px;
}

@media(max-width:768px){
    .hero-content h1 { font-size:38px; }
}
</style>
</head>

<body>

<nav>
<div class="gold">SHARIF ELARABY</div>
<div>
<a href="#about">About</a>
<a href="#services">Services</a>
<a href="#contact">Contact</a>
</div>
</nav>

<section class="hero">
<video autoplay muted loop>
<source src="https://cdn.coverr.co/videos/coverr-luxury-home-exterior-5176/1080p.mp4" type="video/mp4">
</video>
<div class="hero-content">
<h1 class="gold">North Jersey Luxury Authority</h1>
<p>Where Strategy. Precision. And Power Close Deals.</p>
<a href="#contact" class="btn">Schedule Consultation</a>
</div>
</section>

<section id="about" class="section-dark" style="text-align:center;">
<h2 class="gold">The Standard Is Higher Here</h2>
<img src="headshot.jpg" class="headshot">
<p style="max-width:800px;margin:30px auto;">
Sharif Elaraby delivers elite negotiation, luxury positioning, and high-performance strategy across North and Central New Jersey. Under Top Value Realty, every transaction is handled with precision, leverage, and authority.
</p>
</section>

<section id="services" class="section-light">
<h2 class="gold" style="text-align:center;">Services</h2>
<div class="services">
<div class="card">
<h3 class="gold">For Sellers</h3>
<p>Luxury marketing campaigns, strategic pricing, and dominant negotiation.</p>
</div>
<div class="card">
<h3 class="gold">For Buyers</h3>
<p>Off-market access and competitive positioning in NJ’s strongest markets.</p>
</div>
<div class="card">
<h3 class="gold">For Investors</h3>
<p>Multi-family acquisitions and scalable portfolio growth strategy.</p>
</div>
</div>
</section>

<section class="section-dark">
<h2 class="gold" style="text-align:center;">Areas Served</h2>
<div class="areas">
<div class="card">Bergen County</div>
<div class="card">Essex County</div>
<div class="card">Morris County</div>
<div class="card">Passaic County</div>
<div class="card">Union County</div>
<div class="card">Hudson County</div>
</div>
</section>

<section id="contact" class="section-light">
<h2 class="gold" style="text-align:center;">Command Your Next Move</h2>

<form action="https://formspree.io/f/YOUR-FORMSPREE-ID" method="POST">
<input type="text" name="name" placeholder="Full Name" required>
<input type="email" name="email" placeholder="Email Address" required>
<input type="text" name="phone" placeholder="Phone Number">
<textarea name="message" rows="5" placeholder="How can I help you?" required></textarea>
<button type="submit">Book Private Consultation</button>
</form>

<p style="text-align:center;margin-top:20px;">
📞 (973) 832-2716 <br>
📧 selarabypropertiesnj@gmail.com
</p>
</section>

<footer>
<div class="social">
<a href="#">Instagram</a>
<a href="#">LinkedIn</a>
<a href="#">Facebook</a>
</div>
<p style="margin-top:20px;">
Sharif Elaraby | Luxury Real Estate Specialist | Top Value Realty <br>
North & Central New Jersey <br>
© 2026 All Rights Reserved
</p>
</footer>

</body>
</html>

```
  
