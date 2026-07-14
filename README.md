<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>DestinaVerse - Digital Museum</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,Helvetica,sans-serif;
}

body{
background:#f5f5f5;
color:#333;
}

header{
background:linear-gradient(rgba(0,0,0,.6),rgba(0,0,0,.6)),
url("https://images.unsplash.com/photo-1518998053901-5348d3961a04?w=1600");
background-size:cover;
background-position:center;
height:100vh;
color:white;
display:flex;
flex-direction:column;
justify-content:center;
align-items:center;
text-align:center;
padding:20px;
}

header h1{
font-size:60px;
}

header p{
font-size:22px;
margin-top:20px;
width:80%;
}

button{
padding:15px 35px;
margin-top:30px;
border:none;
background:#ff9800;
color:white;
font-size:18px;
cursor:pointer;
border-radius:8px;
}

nav{
background:#111;
padding:15px;
position:sticky;
top:0;
z-index:1000;
}

nav ul{
display:flex;
justify-content:center;
list-style:none;
gap:35px;
}

nav a{
color:white;
text-decoration:none;
font-size:18px;
}

section{
padding:60px 10%;
}

h2{
text-align:center;
margin-bottom:30px;
font-size:40px;
color:#222;
}

.about{
display:grid;
grid-template-columns:1fr 1fr;
gap:40px;
align-items:center;
}

.about img{
width:100%;
border-radius:15px;
}

.gallery{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
gap:20px;
}

.gallery img{
width:100%;
height:250px;
object-fit:cover;
border-radius:12px;
transition:.4s;
}

.gallery img:hover{
transform:scale(1.05);
}

.cards{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
gap:30px;
}

.card{
background:white;
border-radius:12px;
overflow:hidden;
box-shadow:0 5px 15px rgba(0,0,0,.2);
}

.card img{
width:100%;
height:220px;
object-fit:cover;
}

.card h3{
padding:15px;
}

.card p{
padding:0 15px 20px;
}

.timeline{
background:#fff;
border-left:5px solid #ff9800;
padding-left:30px;
}

.timeline div{
margin-bottom:25px;
}

.video-container{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(350px,1fr));
gap:25px;
}

iframe{
width:100%;
height:250px;
border-radius:10px;
}

footer{
background:#111;
color:white;
text-align:center;
padding:30px;
}

@media(max-width:768px){

header h1{
font-size:40px;
}

.about{
grid-template-columns:1fr;
}

nav ul{
flex-wrap:wrap;
}
}
</style>

</head>

<body>

<header>

<h1>DestinaVerse</h1>

<p>
Experience history like never before. Explore famous monuments,
ancient civilizations, cultural heritage, and interactive digital
museum collections from anywhere in the world.
</p>

<button onclick="document.getElementById('about').scrollIntoView({behavior:'smooth'})">
Explore Museum
</button>

</header>

<nav>

<ul>

<li><a href="#about">About</a></li>

<li><a href="#gallery">Gallery</a></li>

<li><a href="#collections">Collections</a></li>

<li><a href="#videos">Videos</a></li>

<li><a href="#timeline">Timeline</a></li>

<li><a href="#contact">Contact</a></li>

</ul>

</nav>

<section id="about">

<h2>About DestinaVerse</h2>

<div class="about">

<img src="https://images.unsplash.com/photo-1566127444979-b3d2b654e3d7?w=800">

<div>

<h3>Discover History Digitally</h3>

<p>

DestinaVerse is a futuristic digital museum that preserves
world heritage through immersive technology. Visitors can explore
historical monuments, cultural artifacts, paintings, sculptures,
and archaeological discoveries from every corner of the globe.

</p>

<br>

<p>

Using modern web technologies, the platform provides interactive
virtual exhibitions, educational resources, and multimedia
experiences for students, tourists, and researchers.

</p>

</div>

</div>

</section>

<section id="gallery">

<h2>Museum Gallery</h2>

<div class="gallery">

<img src="https://images.unsplash.com/photo-1518998053901-5348d3961a04?w=700">

<img src="https://images.unsplash.com/photo-1529429611270-1f5b6f7dcb13?w=700">

<img src="https://images.unsplash.com/photo-1545239351-1141bd82e8a6?w=700">

<img src="https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?w=700">

<img src="https://images.unsplash.com/photo-1473448912268-2022ce9509d8?w=700">

<img src="https://images.unsplash.com/photo-1504198453319-5ce911bafcde?w=700">

</div>

</section>

<section id="collections">

<h2>Featured Collections</h2>

<div class="cards">

<div class="card">

<img src="https://images.unsplash.com/photo-1511818966892-d7d671e672a2?w=800">

<h3>Ancient Civilizations</h3>

<p>
Explore artifacts from Egypt, Rome, Greece, and the Indus Valley.
Discover how ancient societies shaped today's world.
</p>

</div>

<div class="card">

<img src="https://images.unsplash.com/photo-1524492412937-b28074a5d7da?w=800">

<h3>Indian Heritage</h3>

<p>
Learn about India's magnificent forts, temples, sculptures,
paintings, and UNESCO World Heritage Sites.
</p>

</div>

<div class="card">

<img src="https://images.unsplash.com/photo-1520637836862-4d197d17c90a?w=800">

<h3>Modern Art</h3>

<p>
Experience digital paintings, sculptures, photography,
and contemporary masterpieces.
</p>

</div>

</div>

</section>

<section id="videos">

<h2>Virtual Museum Videos</h2>

<div class="video-container">

<iframe src="https://www.youtube.com/embed/M7lc1UVf-VE"
allowfullscreen></iframe>

<iframe src="https://www.youtube.com/embed/aqz-KE-bpKQ"
allowfullscreen></iframe>

</div>

</section>

<section id="timeline">

<h2>Historical Timeline</h2>

<div class="timeline">

<div>
<h3>3000 BCE</h3>
<p>Rise of Ancient Egyptian Civilization.</p>
</div>

<div>
<h3>2500 BCE</h3>
<p>Indus Valley Civilization flourishes.</p>
</div>

<div>
<h3>500 BCE</h3>
<p>Golden Age of Greece and philosophy.</p>
</div>

<div>
<h3>1200 CE</h3>
<p>Construction of iconic castles and temples.</p>
</div>

<div>
<h3>2026</h3>
<p>Digital museums make heritage accessible worldwide.</p>
</div>

</div>

</section>

<section id="contact">

<h2>Contact</h2>

<center>

<p>Email : info@destinaverse.com</p>

<br>

<p>Phone : +91 9876543210</p>

<br>

<p>
Visit our Digital Museum and experience history through technology.
</p>

</center>

</section>

<footer>

<h3>© 2026 DestinaVerse Digital Museum</h3>

<p>Preserving Heritage • Inspiring Future</p>

</footer>

<script>

document.querySelectorAll("nav a").forEach(link=>{

link.addEventListener("click",function(e){

e.preventDefault();

document.querySelector(this.getAttribute("href"))
.scrollIntoView({
behavior:"smooth"
});

});

});

</script>

</body>
</html>
