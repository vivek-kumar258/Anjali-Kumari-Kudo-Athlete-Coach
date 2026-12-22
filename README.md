
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Anjali Kumari | Kudo Athlete & Coach</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    scroll-behavior:smooth;
}

body{
    font-family:Arial, sans-serif;
    background:#10151d;
    color:#fff;
    line-height:1.6;
}

:root{
    --orange:#ff6b35;
    --gold:#f4c66a;
    --dark:#10151d;
    --card:#1b2531;
    --grey:#b8c1cc;
}

.container{
    width:90%;
    max-width:1200px;
    margin:auto;
}

header{
    background:#111923;
    position:sticky;
    top:0;
    z-index:100;
    border-bottom:1px solid #303946;
}

.navbar{
    min-height:75px;
    display:flex;
    justify-content:space-between;
    align-items:center;
    gap:20px;
}

.logo{
    font-size:25px;
    font-weight:900;
    letter-spacing:2px;
}

.logo span{
    color:var(--orange);
}

nav{
    display:flex;
    gap:23px;
    flex-wrap:wrap;
}

nav a{
    color:white;
    text-decoration:none;
    font-size:14px;
    font-weight:bold;
}

nav a:hover{
    color:var(--orange);
}

.hero{
    padding:85px 0;
    background:radial-gradient(circle at 80% 20%,#493025 0%,transparent 35%),
    linear-gradient(120deg,#10151d,#202d3a);
}

.hero-content{
    display:grid;
    grid-template-columns:1.2fr .8fr;
    align-items:center;
    gap:50px;
}

.small-title{
    color:var(--gold);
    font-weight:bold;
    letter-spacing:4px;
    text-transform:uppercase;
}

.hero h1{
    font-size:75px;
    line-height:1.05;
    margin:20px 0;
}

.hero h1 span{
    color:var(--orange);
}

.hero p{
    color:var(--grey);
    font-size:18px;
    max-width:600px;
}

.btn{
    display:inline-block;
    background:var(--orange);
    color:white;
    padding:14px 25px;
    border-radius:7px;
    margin-top:25px;
    text-decoration:none;
    font-weight:bold;
}

.btn:hover{
    background:#e95220;
}

.profile-box{
    background:var(--card);
    padding:12px;
    border-radius:20px;
    border:1px solid #424c58;
}

.profile-box img{
    width:100%;
    height:420px;
    object-fit:cover;
    border-radius:12px;
}

.black-belt{
    background:var(--gold);
    color:#111;
    padding:12px;
    font-weight:900;
    text-align:center;
    margin-top:10px;
    border-radius:7px;
}

.stats{
    background:#f3f5f7;
    color:#111;
    padding:30px 0;
}

.stats-grid{
    display:grid;
    grid-template-columns:repeat(4,1fr);
    text-align:center;
    gap:20px;
}

.stat h2{
    color:#e65d2d;
    font-size:30px;
}

.stat p{
    font-weight:bold;
    font-size:13px;
}

section{
    padding:75px 0;
}

.section-title{
    font-size:40px;
    margin-bottom:12px;
}

.section-subtitle{
    color:var(--grey);
    margin-bottom:35px;
}

.orange{
    color:var(--orange);
}

.about-grid{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:25px;
}

.card{
    background:var(--card);
    border:1px solid #303d49;
    border-radius:12px;
    padding:30px;
}

.card h3{
    color:var(--gold);
    margin-bottom:15px;
}

.card p{
    color:var(--grey);
}

.details{
    margin-top:18px;
}

.details li{
    list-style:none;
    padding:8px 0;
    border-bottom:1px solid #34404c;
}

.details li:before{
    content:"✓ ";
    color:var(--orange);
    font-weight:bold;
}

.achievements{
    background:#151e29;
}

.medal-grid{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:20px;
}

.medal-card{
    background:var(--card);
    border:1px solid #37414e;
    padding:25px;
    border-radius:12px;
}

.medal-card h2{
    color:var(--gold);
    font-size:28px;
}

.medal-card h3{
    margin:12px 0;
}

.medal-card p{
    color:var(--grey);
}

.experience-grid{
    display:grid;
    grid-template-columns:repeat(2,1fr);
    gap:18px;
}

.experience-card{
    background:var(--card);
    padding:22px;
    border-left:4px solid var(--orange);
    border-radius:8px;
}

.experience-card h3{
    font-size:17px;
}

.experience-card p{
    color:var(--gold);
    margin-top:7px;
}

.tournaments{
    background:#151e29;
}

.tournament-grid{
    display:grid;
    grid-template-columns:repeat(2,1fr);
    gap:20px;
}

.tournament-card{
    background:var(--card);
    padding:25px;
    border-radius:12px;
    border:1px solid #37414e;
}

.tournament-card h3{
    color:var(--gold);
    margin-bottom:15px;
}

.tournament-card li{
    color:var(--grey);
    margin:10px 0 0 18px;
}

.gallery{
    background:#f2f4f6;
    color:#111;
}

.gallery .section-subtitle{
    color:#666;
}

.gallery-grid{
    display:grid;
    grid-template-columns:repeat(5,1fr);
    gap:15px;
}

.gallery-grid img{
    width:100%;
    height:190px;
    object-fit:cover;
    border-radius:10px;
    transition:.3s;
}

.gallery-grid img:hover{
    transform:scale(1.04);
}

.certificates-grid{
    display:grid;
    grid-template-columns:repeat(5,1fr);
    gap:15px;
}

.certificate{
    background:white;
    color:#111;
    padding:10px;
    border-radius:8px;
    text-align:center;
}

.certificate img{
    width:100%;
    height:150px;
    object-fit:contain;
}

.certificate h4{
    margin:10px 0 5px;
}

.contact{
    background:linear-gradient(120deg,#e85d2d,#ff804b);
    text-align:center;
}

.contact h2{
    font-size:40px;
}

.contact p{
    margin:15px 0;
}

.contact .btn{
    background:#111923;
}

footer{
    padding:25px;
    text-align:center;
    color:#aab5c3;
    background:#0b1017;
}

/* TABLET */
@media(max-width:900px){

    .hero-content{
        grid-template-columns:1fr 1fr;
    }

    .hero h1{
        font-size:55px;
    }

    .gallery-grid,
    .certificates-grid{
        grid-template-columns:repeat(3,1fr);
    }

    .medal-grid{
        grid-template-columns:repeat(2,1fr);
    }
}

/* MOBILE */
@media(max-width:600px){

    .navbar{
        padding:15px 0;
        flex-direction:column;
    }

    nav{
        justify-content:center;
        gap:12px;
    }

    nav a{
        font-size:12px;
    }

    .hero{
        padding:55px 0;
    }

    .hero-content{
        grid-template-columns:1fr;
        text-align:center;
    }

    .hero h1{
        font-size:48px;
    }

    .hero p{
        font-size:15px;
    }

    .profile-box{
        max-width:350px;
        margin:auto;
    }

    .profile-box img{
        height:350px;
    }

    .stats-grid{
        grid-template-columns:repeat(2,1fr);
    }

    .section-title{
        font-size:30px;
    }

    .about-grid,
    .experience-grid,
    .tournament-grid{
        grid-template-columns:1fr;
    }

    .medal-grid{
        grid-template-columns:1fr 1fr;
    }

    .medal-card{
        padding:15px;
    }

    .medal-card h2{
        font-size:22px;
    }

    .gallery-grid,
    .certificates-grid{
        grid-template-columns:repeat(2,1fr);
    }

    .gallery-grid img{
        height:150px;
    }

    .certificate img{
        height:120px;
    }

    .contact h2{
        font-size:30px;
    }
}

</style>
</head>

<body>

<header>
<div class="container navbar">
    <div class="logo">ANJALI<span>.</span></div>

    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#achievements">Achievements</a>
        <a href="#experience">Experience</a>
        <a href="#gallery">Gallery</a>
        <a href="#certificates">Certificates</a>
        <a href="#contact">Contact</a>
    </nav>
</div>
</header>

<!-- HERO SECTION -->

<section class="hero" id="home">
<div class="container hero-content">

<div>
    <div class="small-title">Kudo Athlete | Coach | Referee</div>

    <h1>ANJALI <span>KUMARI</span></h1>

    <p>
    1st Degree Black Belt in Kudo, Certified Kudo Coach
    and Certified Kudo Referee. Dedicated martial artist
    with 4 years of player experience and 3 years of
    coaching experience.
    </p>

    <a href="#achievements" class="btn">Explore Achievements</a>
</div>

<div class="profile-box">
    <img src="https://www.dropbox.com/scl/fi/4oru2qreo4i4z4nflmgsi/WhatsApp-Image-2026-12-06-at-7.35.25-PM.jpeg?rlkey=fwo4zvn7op0k2w5cpjtjokldf&dl=0" alt="Anjali Kumari">
    <div class="black-belt">1ST DEGREE BLACK BELT</div>
</div>

</div>
</section>

<!-- STATS -->

<div class="stats">
<div class="container stats-grid">

<div class="stat">
<h2>4 Years</h2>
<p>Player Experience</p>
</div>

<div class="stat">
<h2>3 Years</h2>
<p>Coaching Experience</p>
</div>

<div class="stat">
<h2>4 Times</h2>
<p>Delhi State Gold</p>
</div>

<div class="stat">
<h2>3 Times</h2>
<p>District Gold</p>
</div>

</div>
</div>

<!-- ABOUT -->

<section id="about">
<div class="container">

<h2 class="section-title">About <span class="orange">Me</span></h2>
<p class="section-subtitle">Professional Kudo Athlete and Certified Coach</p>

<div class="about-grid">

<div class="card">
<h3>Professional Profile</h3>
<p>
Anjali Kumari is a Kudo athlete, coach and referee
with experience in district, state, national and
international tournaments. She also provides
self-defence training in schools.
</p>

<ul class="details">
<li>1st Degree Black Belt</li>
<li>Certified Kudo Coach</li>
<li>Certified Kudo Referee</li>
<li>4 Years Player Experience</li>
<li>3 Years Coaching Experience</li>
</ul>
</div>

<div class="card">
<h3>Contact Information</h3>
<ul class="details">
<li>Phone: +91 8894105475</li>
<li>Email: anjalikudodelhi220@gmail.com</li>
<li>Location: Sarita Vihar, New Delhi</li>
</ul>
</div>

</div>
</div>
</section>

<!-- ACHIEVEMENTS -->

<section class="achievements" id="achievements">
<div class="container">

<h2 class="section-title">My <span class="orange">Achievements</span></h2>
<p class="section-subtitle">Medals and Competition Records</p>

<div class="medal-grid">

<div class="medal-card">
<h2>03 GOLD</h2>
<h3>District</h3>
<p>3 Times Gold Medalist in District Championships.</p>
</div>

<div class="medal-card">
<h2>04 GOLD</h2>
<h3>Delhi State</h3>
<p>4 Times Gold Medalist in Delhi State.</p>
</div>

<div class="medal-card">
<h2>02 GOLD</h2>
<h3>National Championship Cup</h3>
<p>2 Times Gold Medalist.</p>
</div>

<div class="medal-card">
<h2>1G | 2S | 1B</h2>
<h3>National</h3>
<p>1 Gold, 2 Silver and 1 Bronze Medal.</p>
</div>

<div class="medal-card">
<h2>2S | 1B</h2>
<h3>A.K. International</h3>
<p>2 Silver and 1 Bronze Medal.</p>
</div>

<div class="medal-card">
<h2>4G | 1B</h2>
<h3>Federation Cup</h3>
<p>4 Gold and 1 Bronze Medal.</p>
</div>

</div>
</div>
</section>

<!-- EXPERIENCE -->

<section id="experience">
<div class="container">

<h2 class="section-title">Coaching <span class="orange">Experience</span></h2>

<div class="experience-grid">

<div class="experience-card">
<h3>Onija Martial Arts & Sports Academy — Sarita Vihar</h3>
<p>3 Years</p>
</div>

<div class="experience-card">
<h3>Onija Martial Arts & Sports Academy — Jaitpur</h3>
<p>1.5 Years</p>
</div>

<div class="experience-card">
<h3>Onija Martial Arts & Sports Academy — Lajpat Nagar</h3>
<p>1 Year</p>
</div>

<div class="experience-card">
<h3>School of Excellence, Kalkaji</h3>
<p>Self Defence Classes</p>
</div>

<div class="experience-card">
<h3>Sarvodaya (Co-Ed), No. 2 Kalkaji</h3>
<p>Self Defence Classes</p>
</div>

<div class="experience-card">
<h3>Dr. B.R. Ambedkar School of Specialized Excellence, Kalkaji</h3>
<p>Self Defence Classes</p>
</div>

</div>
</div>
</section>

<!-- TOURNAMENTS -->

<section class="tournaments">
<div class="container">

<h2 class="section-title">Tournaments & <span class="orange">Seminars</span></h2>

<div class="tournament-grid">

<div class="tournament-card">
<h3>Kudo Training Seminars</h3>
<ul>
<li>2nd Delhi State Kudo Training Seminar 2024</li>
<li>3rd Delhi State Kudo Training Seminar 2025</li>
<li>4th Delhi State Kudo Training Seminar 2026</li>
</ul>
</div>

<div class="tournament-card">
<h3>Kudo District</h3>
<ul>
<li>1st South East District Kudo Championship 2024-25</li>
<li>Delhi Olympic Association (Delhi Games-2025)</li>
<li>2nd South East District Kudo Championship 2026-27</li>
</ul>
</div>

<div class="tournament-card">
<h3>Kudo State Championship</h3>
<ul>
<li>3rd Delhi State Kudo Championship 2023-24</li>
<li>4th Delhi State Kudo Championship 2024-25</li>
<li>5th Delhi State Kudo Championship 2025-26</li>
<li>6th Delhi State Kudo Championship 2026-27</li>
</ul>
</div>

<div class="tournament-card">
<h3>National Championship Cup</h3>
<ul>
<li>3rd Kudo National Championship Cup 2025-26</li>
<li>4th Kudo National Championship Cup 2026-27</li>
</ul>
</div>

<div class="tournament-card">
<h3>Kudo National Tournament</h3>
<ul>
<li>14th Kudo National Tournament 2023-24</li>
<li>15th Kudo National Tournament 2024-25</li>
<li>16th Kudo National Tournament 2025-26</li>
<li>17th Kudo National Tournament 2026-27</li>
</ul>
</div>

<div class="tournament-card">
<h3>Akshay Kumar International Tournament</h3>
<ul>
<li>Akshay Kumar 15th International Kudo Tournament 2023-24</li>
<li>Akshay Kumar 16th International Kudo Tournament 2024-25</li>
<li>Akshay Kumar 17th International Kudo Tournament 2025-26</li>
<li>Akshay Kumar 18th International Kudo Tournament 2026-27</li>
</ul>
</div>

<div class="tournament-card">
<h3>Federation Cup Tournament</h3>
<ul>
<li>4th Kudo Federation Cup 2023-24</li>
<li>5th Kudo Federation Cup 2024-25</li>
<li>6th Kudo Federation Cup 2025-26</li>
<li>7th Kudo Federation Cup 2026-27</li>
</ul>
</div>

</div>
</div>
</section>

<!-- PHOTO GALLERY -->

<section class="gallery" id="gallery">
<div class="container">

<h2 class="section-title">Photo <span class="orange">Gallery</span></h2>
<p class="section-subtitle">My Kudo Journey</p>

<div class="gallery-grid">
<img src="https://www.dropbox.com/scl/fi/113bmz4wcs7tt4fgh8zjf/WhatsApp-Image-2026-12-06-at-7.35.24-PM.jpeg?rlkey=fjgt208hicwhg6mrwz5gvpp76&dl=0" alt="Gallery photo 1">
<img src="https://www.dropbox.com/scl/fi/gv4cmmvw1137nre1wkiay/WhatsApp-Image-2026-12-06-at-8.03.49-PM.jpeg?rlkey=f7c9u8hzyamp941a5ac533j5e&dl=0" alt="Gallery photo 2">
<img src="https://www.dropbox.com/scl/fi/54f2eskyrz3avecm5dijt/WhatsApp-Image-2026-12-06-at-8.04.13-PM.jpeg?rlkey=u2esi20ug689uxop8fopwk3cd&dl=0" alt="Gallery photo 3">
<img src="https://www.dropbox.com/scl/fi/lm52vf64amdrqqaw5y1oc/WhatsApp-Image-2026-12-06-at-8.06.13-PM.jpeg?rlkey=alimdusgzg4m1awnqszvfvuo4&dl=0" alt="Gallery photo 4">
<img src="https://www.dropbox.com/scl/fi/uiepaszyouc86jw77d0u6/WhatsApp-Image-2026-12-06-at-8.09.01-PM.jpeg?rlkey=szmkxsco05crj7rcdiz2io8r5&dl=0" alt="Gallery photo 5">
<img src="https://www.dropbox.com/scl/fi/uodvpx01y1utmmgfty05a/WhatsApp-Image-2026-12-06-at-8.11.32-PM.jpeg?rlkey=r9kh6c7phemawerr4l0tcohj1&dl=0" alt="Gallery photo 6">
<img src="https://www.dropbox.com/scl/fi/4oru2qreo4i4z4nflmgsi/WhatsApp-Image-2026-12-06-at-7.35.25-PM.jpeg?rlkey=fwo4zvn7op0k2w5cpjtjokldf&dl=0" alt="Gallery photo 7">
<img src="https://www.dropbox.com/scl/fi/xyo3yj6re0kj13h5wjfv5/WhatsApp-Image-2026-12-06-at-7.35.25-PM-1.jpeg?rlkey=tjabntj2z44u34e7uk22wynxz&dl=0" alt="Gallery photo 8">
</div>

</div>
</section>

<!-- CERTIFICATES -->

<section id="certificates">
<div class="container">

<h2 class="section-title">My <span class="orange">Certificates</span></h2>
<p class="section-subtitle">Training and Professional Recognition</p>

<div class="certificates-grid">

<div class="certificate">
<img src="https://www.dropbox.com/scl/fi/ttcye5nq8e2lild46bti3/REFEREE-Certificate.pdf?rlkey=24rqbuv9ctprq40mpwuwvi708&dl=0" alt="Certificate 1">
<h4>Certificate 01</h4>
</div>

<div class="certificate">
<img src="https://www.dropbox.com/scl/fi/w0w6tbhcb67leb9qy0091/A.K-International-tournament.pdf?rlkey=ag925jco6y7os6jnlm14q6czy&dl=0" alt="Certificate 2">
<h4>Certificate 02</h4>
</div>

<div class="certificate">
<img src="https://www.dropbox.com/scl/fi/z0a2tol3iad6zgyadmiaw/District-certificate.pdf?rlkey=ipbxktm65opmni1tvkgwqhv05&dl=0" alt="Certificate 3">
<h4>Certificate 03</h4>
</div>

<div class="certificate">
<img src="https://www.dropbox.com/scl/fi/wlbu2e4hw6p5ixqbp7wxb/Federation-Cup.pdf?rlkey=dwuzlpzuj5r9cfz1l7ohc3lqe&dl=0" alt="Certificate 4">
<h4>Certificate 04</h4>
</div>

<div class="certificate">
<img src="https://www.dropbox.com/scl/fi/gsr170i5pg6yiw0va2umf/kudo-State-certificate.pdf?rlkey=l6ewdrygzgug15p1bha4cyq6z&dl=0" alt="Certificate 5">
<h4>Certificate 05</h4>
</div>

<div class="certificate">
<img src="https://www.dropbox.com/scl/fi/v5r44csb6pxukfk4j90zz/kudo-training-seminar.pdf?rlkey=byekihylgspkq2nm8yglkrx8k&dl=0" alt="Certificate 6">
<h4>Certificate 06</h4>
</div>

<div class="certificate">
<img src="https://www.dropbox.com/scl/fi/70hw0vbem6a8f8kfkra3v/LICENCE-coach-referee.pdf?rlkey=h0fqr11etu06ly33h6ki38azw&dl=0" alt="Certificate 7">
<h4>Certificate 07</h4>
</div>

<div class="certificate">
<img src="https://www.dropbox.com/scl/fi/he2tr7w7wq7i068y6yiy6/national-Championship-cup.pdf?rlkey=v8t9pg18m3sjpyclqt02tnkij&dl=0" alt="Certificate 8">
<h4>Certificate 08</h4>
</div>

<div class="certificate">
<img src="https://www.dropbox.com/scl/fi/0vqk36w456gwgyma42h46/National-Tournament-1.pdf?rlkey=92d1x1qytrh1j4c3kn90u6fl5&dl=0" alt="Certificate 9">
<h4>Certificate 09</h4>
</div>

<div class="certificate">
<img src="https://www.dropbox.com/scl/fi/20gw08iktgvrz217fpgve/School-experience-certificate.pdf?rlkey=zgsil52m9u6brcti00iyp7fs8&dl=0" alt="Certificate 10">
<h4>Certificate 10</h4>
</div>

</div>
</div>
</section>

<!-- CONTACT -->

<section class="contact" id="contact">
<div class="container">

<h2>Let's Connect!</h2>

<p>
For Kudo Coaching and Self Defence Training Enquiries
</p>

<a href="tel:+918894105475" class="btn">
Call +91 8894105475
</a>

<a href="mailto:anjalikudodelhi220@gmail.com" class="btn">
Send Email
</a>

</div>
</section>

<footer>
<p>© 2026 Anjali Kumari | Kudo Athlete & Coach</p>
<p>Sarita Vihar, New Delhi</p>
</footer>

</body>
</html>
