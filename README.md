# Ex.07 Restaurant Website
## Date:

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in the given URL.
## PROGRAM:
```
administration.html
{%load static %}
<!DOCTYPE html>
<html lang="en"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1.0"><title>Royal Spice | Administration</title><link rel="stylesheet" href="{%static 'style.css'%}"></head><body>
<header class="site-header"><a class="brand" href="index.html"><span class="brand-mark">✦</span><span>ROYAL <b>SPICE</b><small>AUTHENTIC INDIAN CUISINE</small></span></a></header>
<nav class="navbar">
<a href="{% url 'index' %}">Home</a>
<a href="{% url 'menu' %}">Menu</a>
<a href="{% url 'administration' %}">Administration</a>
<a href="{% url 'contact' %}">Contact Us</a>
</nav>
<main class="container"><section class="page-heading"><p class="eyebrow">THE PEOPLE BEHIND THE EXPERIENCE</p><h1>Our Administration</h1><p>Meet the team committed to quality, service and hospitality.</p></section>
<div class="team-grid">
<article class="team-card"><img src="https://images.unsplash.com/photo-1568602471122-7832951cc4c5?auto=format&fit=crop&w=600&q=80" alt="Restaurant manager"><h3>Arun Kumar</h3><p>General Manager</p></article>
<article class="team-card"><img src="https://images.unsplash.com/photo-1580489944761-15a19d654956?auto=format&fit=crop&w=600&q=80" alt="Operations manager"><h3>Priya Sharma</h3><p>Operations Manager</p></article>
<article class="team-card"><img src="https://images.unsplash.com/photo-1500648767791-00dcc994a43e?auto=format&fit=crop&w=600&q=80" alt="Head chef"><h3>Rahul Dev</h3><p>Head Chef</p></article>
<article class="team-card"><img src="https://images.unsplash.com/photo-1534528741775-53994a69daeb?auto=format&fit=crop&w=600&q=80" alt="HR manager"><h3>Ananya Rao</h3><p>HR Manager</p></article>
<article class="team-card"><img src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?auto=format&fit=crop&w=600&q=80" alt="Finance manager"><h3>Vikram Singh</h3><p>Finance Manager</p></article>
<article class="team-card"><img src="https://images.unsplash.com/photo-1544005313-94ddf0286df2?auto=format&fit=crop&w=600&q=80" alt="Customer relations manager"><h3>Meera Nair</h3><p>Customer Relations Manager</p></article>
</div></main><footer class="footer"><p>© 2026 Royal Spice Restaurant · Designed by <strong>pugazh R</strong></p></footer></body></html>

contact.html
{%load static %}
<!DOCTYPE html>
<html lang="en"><head><meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1.0"><title>Royal Spice | Contact Us</title><link rel="stylesheet" href="{%static 'style.css'%}"></head><body>
<header class="site-header"><a class="brand" href="index.html"><span class="brand-mark">✦</span><span>ROYAL <b>SPICE</b><small>AUTHENTIC INDIAN CUISINE</small></span></a></header>
<nav class="navbar">
<a href="{% url 'index' %}">Home</a>
<a href="{% url 'menu' %}">Menu</a>
<a href="{% url 'administration' %}">Administration</a>
<a href="{% url 'contact' %}">Contact Us</a>
</nav>
<main class="container"><section class="page-heading"><p class="eyebrow">WE WOULD LOVE TO HEAR FROM YOU</p><h1>Contact Us</h1><p>Visit us, call us or send us an email.</p></section>
<section class="contact-layout"><div class="contact-panel"><h2>Get in Touch</h2><div class="contact-item"><span>⌖</span><div><h3>Address</h3><p>12, Grand Spice Avenue,<br>Anna Nagar, Chennai, Tamil Nadu 600040, India</p></div></div><div class="contact-item"><span>☎</span><div><h3>Phone</h3><p>+91 98765 43210</p></div></div><div class="contact-item"><span>✉</span><div><h3>Email</h3><p>hello@royalspice.example</p></div></div><div class="contact-item"><span>◷</span><div><h3>Opening Hours</h3><p>Monday – Sunday: 11:00 AM – 10:30 PM</p></div></div></div>
<div class="contact-note"><h2>Come hungry. Leave happy.</h2><p>Whether you are planning a family lunch, a casual dinner or a special celebration, our team is ready to welcome you.</p><div class="map-placeholder">ROYAL SPICE<br><small>Anna Nagar · Chennai</small></div></div></section></main><footer class="footer"><p>© 2026 Royal Spice Restaurant · Designed by <strong>pugazh R</strong></p></footer></body></html>

index.html
{%load static %}
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1.0"><title>Royal Spice | Home</title><link rel="stylesheet" href="{%static 'style.css'%}"></head>
<body>
<header class="site-header"><a class="brand" href="{% url 'index' %}"><span class="brand-mark">✦</span><span>ROYAL <b>SPICE</b><small>AUTHENTIC INDIAN CUISINE</small></span></a></header>
<nav class="navbar">
<a href="{% url 'index' %}">Home</a>
<a href="{% url 'menu' %}">Menu</a>
<a href="{% url 'administration' %}">Administration</a>
<a href="{% url 'contact' %}">Contact Us</a>
</nav>
<main class="container">
<section class="hero"><div class="hero-content"><p class="eyebrow">A TASTE OF TRADITION</p><h1>Celebrate Flavours.<br>Share Happiness.</h1><p>Discover authentic Indian recipes, freshly prepared with aromatic spices and the finest ingredients. Make every meal a royal experience.</p><a class="button" href="menu.html">EXPLORE OUR MENU</a></div></section>
<section class="home-cards">
<article class="feature-card"><h2>Our Special Menu</h2><img src="https://images.unsplash.com/photo-1565557623262-b51c2513a641?auto=format&fit=crop&w=900&q=85" alt="Indian curry"><p>Traditional favourites and chef's specials, prepared fresh every day.</p><a href="menu.html" class="text-link">View all dishes →</a></article>
<article class="feature-card"><h2>Gather Around</h2><img src="https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?auto=format&fit=crop&w=900&q=85" alt="Restaurant dining area"><p>A warm, welcoming place for family dinners, celebrations and friends.</p><a href="contact.html" class="text-link">Plan your visit →</a></article>
<article class="feature-card"><h2>Meet Our Team</h2><img src="https://images.unsplash.com/photo-1577219491135-ce391730fb2c?auto=format&fit=crop&w=900&q=85" alt="Chef preparing food"><p>Our passionate team brings care, creativity and hospitality to your table.</p><a href="administration.html" class="text-link">Meet the team →</a></article>
</section>
<section class="welcome"><h2>Welcome to Royal Spice</h2><p>From comforting classics to celebratory feasts, every plate is made to bring people together. We believe great food begins with quality ingredients, careful preparation and a generous serving of hospitality.</p></section>
</main>
<footer class="footer"><p>© 2026 Royal Spice Restaurant · Designed by <strong>pugazh R</strong></p></footer>
</body></html>

menu.html
{%load static %}
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><meta name="viewport" content="width=device-width, initial-scale=1.0"><title>Royal Spice | Menu</title><link rel="stylesheet" href="{%static 'style.css'%}"></head>
<body>
<header class="site-header"><a class="brand" href="{% url 'menu' %}"><span class="brand-mark">✦</span><span>ROYAL <b>SPICE</b><small>AUTHENTIC INDIAN CUISINE</small></span></a></header>
<nav class="navbar">
<a href="{% url 'index' %}">Home</a>
<a href="{% url 'menu' %}">Menu</a>
<a href="{% url 'administration' %}">Administration</a>
<a href="{% url 'contact' %}">Contact Us</a>
</nav>
<main class="container">
<section class="hero"><div class="hero-content"><p class="eyebrow">A TASTE OF TRADITION</p><h1>Celebrate Flavours.<br>Share Happiness.</h1><p>Discover authentic Indian recipes, freshly prepared with aromatic spices and the finest ingredients. Make every meal a royal experience.</p><a class="button" href="menu.html">EXPLORE OUR MENU</a></div></section>
<section class="home-cards">
<article class="feature-card"><h2>Our Special Menu</h2><img src="https://images.unsplash.com/photo-1565557623262-b51c2513a641?auto=format&fit=crop&w=900&q=85" alt="Indian curry"><p>Traditional favourites and chef's specials, prepared fresh every day.</p><a href="menu.html" class="text-link">View all dishes →</a></article>
<article class="feature-card"><h2>Gather Around</h2><img src="https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?auto=format&fit=crop&w=900&q=85" alt="Restaurant dining area"><p>A warm, welcoming place for family dinners, celebrations and friends.</p><a href="contact.html" class="text-link">Plan your visit →</a></article>
<article class="feature-card"><h2>Meet Our Team</h2><img src="https://images.unsplash.com/photo-1577219491135-ce391730fb2c?auto=format&fit=crop&w=900&q=85" alt="Chef preparing food"><p>Our passionate team brings care, creativity and hospitality to your table.</p><a href="administration.html" class="text-link">Meet the team →</a></article>
</section>
<section class="welcome"><h2>Welcome to Royal Spice</h2><p>From comforting classics to celebratory feasts, every plate is made to bring people together. We believe great food begins with quality ingredients, careful preparation and a generous serving of hospitality.</p></section>
</main>
<footer class="footer"><p>© 2026 Royal Spice Restaurant · Designed by <strong>pugazh R</strong></p></footer>
</body></html>

style.css
css

* {
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    margin: 0;
    background: #f1f2ed;
    color: #202b25;
    font-family: Georgia, 'Times New Roman', serif;
    line-height: 1.6;
}

/* Header */
.site-header {
    height: 150px;
    display: flex;
    align-items: center;
    justify-content: center;
}

.brand {
    display: flex;
    align-items: center;
    gap: 17px;
    text-decoration: none;
    color: #244b3d;
    font-family: Georgia, serif;
    font-size: clamp(27px, 4vw, 43px);
    font-weight: bold;
    letter-spacing: 7px;
}

.brand b {
    color: #b87935;
}

.brand small {
    display: block;
    font: bold 10px Arial, sans-serif;
    letter-spacing: 3px;
    text-align: center;
    margin-top: 3px;
    color: #7a8c80;
}

.brand-mark {
    font-size: 62px;
    color: #b87935;
    transform: rotate(-18deg);
}

/* Navigation */
.navbar {
    margin: 0 auto 38px;
    width: 91.5%;
    min-height: 62px;
    background: #253c32;
    border-radius: 20px;
    display: flex;
    align-items: center;
    justify-content: space-around;
    padding: 8px 15px;
    gap: 10px;
}

.navbar a {
    color: #fff;
    text-decoration: none;
    font: bold clamp(15px, 2vw, 23px) Arial, sans-serif;
    padding: 8px 13px;
    border-radius: 10px;
}

.navbar a:hover,
.navbar a.active {
    background: #b87935;
    color: #fff;
}

/* Container */
.container {
    width: 91.5%;
    max-width: 1400px;
    margin: 0 auto;
}

/* Hero Section */
.hero {
    min-height: 320px;
    border-radius: 22px;
    overflow: hidden;
    background: linear-gradient(
        90deg,
        rgba(17, 35, 27, .86),
        rgba(17, 35, 27, .22)
    ),
    url('https://images.unsplash.com/photo-1547592180-85f173990554?auto=format&fit=crop&w=1800&q=90')
    center 48%/cover;
    display: flex;
    align-items: center;
    padding: 42px 5%;
    color: #fff;
}

.hero-content {
    max-width: 650px;
}

.eyebrow {
    font: bold 12px Arial, sans-serif;
    letter-spacing: 3px;
    color: #b87935;
}

.hero .eyebrow {
    color: #f1c88e;
}

.hero h1 {
    font-size: clamp(36px, 5vw, 58px);
    line-height: 1.08;
    margin: 10px 0 15px;
}

.hero p:not(.eyebrow) {
    font-size: 17px;
    max-width: 620px;
}

/* Button */
.button {
    display: inline-block;
    margin-top: 14px;
    background: #c18442;
    color: white;
    text-decoration: none;
    padding: 12px 22px;
    border-radius: 7px;
    font: bold 12px Arial, sans-serif;
    letter-spacing: 1px;
}

/* Home Cards */
.home-cards {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 22px;
    margin: 24px 0;
}

.feature-card {
    background: #f5e5d3;
    border-radius: 22px;
    padding: 24px 22px 26px;
    box-shadow: 0 5px 16px #263b3010;
}

.feature-card h2 {
    font-size: 27px;
    margin: 0 0 20px;
    color: #202b25;
}

.feature-card img {
    width: 100%;
    height: 190px;
    object-fit: cover;
    border-radius: 4px;
}

.feature-card p {
    margin: 12px 0;
}

.text-link {
    color: #285441;
    font-weight: bold;
    text-decoration: none;
}

/* Welcome */
.welcome {
    padding: 20px 4% 38px;
    text-align: center;
    max-width: 850px;
    margin: auto;
}

.welcome h2 {
    font-size: 30px;
    margin-bottom: 5px;
}

/* Page Heading */
.page-heading {
    text-align: center;
    padding: 14px 0 28px;
}

.page-heading h1 {
    font-size: 43px;
    margin: 0;
    color: #244b3d;
}

.page-heading p:last-child {
    margin: 4px 0;
    color: #647269;
}

/* Menu */
.menu-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
    margin-bottom: 48px;
}

.food-card {
    background: #f5e5d3;
    border-radius: 15px;
    overflow: hidden;
    box-shadow: 0 5px 15px #263b3010;
}

.food-card img {
    width: 100%;
    height: 190px;
    object-fit: cover;
    display: block;
}

.food-card div {
    padding: 14px 18px 18px;
}

.food-card h3 {
    margin: 0 0 5px;
    font-size: 20px;
}

.food-card p {
    margin: 0 0 8px;
    color: #657168;
    font-size: 14px;
}

.food-card b {
    color: #a76528;
}

/* Team */
.team-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 22px;
    margin-bottom: 48px;
}

.team-card {
    text-align: center;
    background: #f5e5d3;
    border-radius: 16px;
    padding: 18px;
    box-shadow: 0 5px 15px #263b3010;
}

.team-card img {
    width: 100%;
    height: 230px;
    object-fit: cover;
    border-radius: 10px;
}

.team-card h3 {
    margin: 10px 0 0;
    font-size: 21px;
}

.team-card p {
    margin: 2px 0;
    color: #9a642f;
    font-weight: bold;
}

/* Contact */
.contact-layout {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 25px;
    margin: 0 0 50px;
}

.contact-panel,
.contact-note {
    background: #f5e5d3;
    border-radius: 18px;
    padding: 28px;
}

.contact-panel h2,
.contact-note h2 {
    font-size: 28px;
    margin: 0 0 20px;
}

.contact-item {
    display: flex;
    gap: 15px;
    margin: 18px 0;
}

.contact-item > span {
    font-size: 25px;
    color: #b87935;
    width: 28px;
}

.contact-item h3 {
    margin: 0;
    font-size: 17px;
}

.contact-item p {
    margin: 2px 0;
    color: #59665e;
}

/* Map */
.map-placeholder {
    margin-top: 25px;
    min-height: 155px;
    border-radius: 12px;
    background: linear-gradient(135deg, #d7dfd4, #b7c8b9);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    color: #294d3c;
    font: bold 20px Arial, sans-serif;
    letter-spacing: 2px;
    text-align: center;
}

.map-placeholder small {
    font-size: 12px;
    margin-top: 5px;
}

/* Footer */
.footer {
    margin-top: 25px;
    background: #253c32;
    color: #f6f1e8;
    text-align: center;
    padding: 19px 12px;
    font: 14px Arial, sans-serif;
}

.footer p {
    margin: 0;
}

.footer strong {
    color: #f1c88e;
}

/* Tablet Responsive */
@media (max-width: 800px) {
    .site-header {
        height: 120px;
    }

    .navbar {
        width: 94%;
        flex-wrap: wrap;
        border-radius: 14px;
        margin-bottom: 24px;
    }

    .navbar a {
        font-size: 15px;
        padding: 7px 9px;
    }

    .container {
        width: 94%;
    }

    .home-cards,
    .menu-grid,
    .team-grid {
        grid-template-columns: repeat(2, 1fr);
    }

    .contact-layout {
        grid-template-columns: 1fr;
    }

    .hero {
        min-height: 300px;
    }
}

/* Mobile Responsive */
@media (max-width: 540px) {
    .brand {
        letter-spacing: 3px;
    }

    .brand-mark {
        font-size: 45px;
    }

    .navbar {
        justify-content: center;
    }

    .navbar a {
        font-size: 13px;
    }

    .home-cards,
    .menu-grid,
    .team-grid {
        grid-template-columns: 1fr;
    }

    .feature-card img,
    .food-card img {
        height: 210px;
    }

    .hero {
        padding: 30px 7%;
    }

    .hero h1 {
        font-size: 37px;
    }

    .page-heading h1 {
        font-size: 35px;
    }

    .team-card img {
        height: 280px;
    }
}
```

## OUTPUT:

![alt text](<Screenshot 2026-12-05 232455.png>)
![alt text](web5...png)
<img width="1080" height="488" alt="WhatsApp Image 2026-12-05 at 11 40 59 PM" src="https://github.com/user-attachments/assets/2d1baab8-38bc-453a-8215-c05a2d0065bf" />


## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
