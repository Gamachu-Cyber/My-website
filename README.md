<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Gamachu | Developer Portfolio</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial;
}

body{
    background:#0f172a;
    color:white;
    scroll-behavior:smooth;
}

/* NAV */
nav{
    position:fixed;
    width:100%;
    background:rgba(17,24,39,0.9);
    backdrop-filter:blur(10px);
    padding:15px;
    display:flex;
    justify-content:space-between;
    align-items:center;
    z-index:1000;
}

nav a{
    color:white;
    margin:0 10px;
    text-decoration:none;
    transition:0.3s;
}

nav a:hover{
    color:#38bdf8;
}

/* HERO */
.hero{
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    flex-direction:column;
    text-align:center;
    background:linear-gradient(120deg,#0f172a,#1e3a8a);
}

.hero h1{
    font-size:45px;
    animation:fadeIn 2s ease-in-out;
}

.typing{
    color:#38bdf8;
    margin-top:10px;
    font-size:22px;
}

/* SECTION */
section{
    padding:90px 20px;
    max-width:1100px;
    margin:auto;
}

h2{
    text-align:center;
    margin-bottom:30px;
    color:#38bdf8;
}

/* GRID */
.grid{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
}

/* CARD */
.card{
    background:rgba(31,41,55,0.8);
    border-radius:15px;
    overflow:hidden;
    transition:0.4s;
    box-shadow:0 0 15px rgba(56,189,248,0.1);
}

.card:hover{
    transform:translateY(-10px);
    box-shadow:0 0 25px rgba(56,189,248,0.4);
}

.card img{
    width:100%;
    height:180px;
    object-fit:cover;
}

.card-content{
    padding:15px;
}

/* BADGE */
.badge{
    display:inline-block;
    padding:5px 10px;
    background:#38bdf8;
    color:#0f172a;
    border-radius:20px;
    font-size:12px;
    margin-top:8px;
}

/* CONTACT */
.contact{
    text-align:center;
    background:#111827;
    padding:40px;
    border-radius:15px;
}

/* ANIMATION */
@keyframes fadeIn{
    from{opacity:0; transform:translateY(-20px);}
    to{opacity:1; transform:translateY(0);}
}
</style>
</head>

<body>

<!-- NAV -->
<nav>
    <h3>Gamachu 🚀</h3>
    <div>
        <a href="#home">Home</a>
        <a href="#projects">Projects</a>
        <a href="#achievements">Achievements</a>
        <a href="#contact">Contact</a>
    </div>
</nav>

<!-- HERO -->
<div class="hero" id="home">
    <h1>Hi, I'm Gamachu Daraje 👨‍💻</h1>
    <div class="typing" id="typing"></div>
</div>

<!-- PROJECTS -->
<section id="projects">
<h2>My Projects</h2>

<div class="grid">

    <div class="card">
        <img src="https://images.unsplash.com/photo-1555066931-4365d14bab8c">
        <div class="card-content">
            <h3>Student Management System</h3>
            <p>Efficient system for managing students and records.</p>
            <div class="badge">HTML + JS</div>
        </div>
    </div>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1581091012184-5c1d6a0b6c7c">
        <div class="card-content">
            <h3>Registration System</h3>
            <p>Secure form validation and user registration system.</p>
            <div class="badge">Web App</div>
        </div>
    </div>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1522071820081-009f0129c71c">
        <div class="card-content">
            <h3>Portfolio Website</h3>
            <p>Modern responsive personal portfolio design.</p>
            <div class="badge">Frontend</div>
        </div>
    </div>

</div>
</section>

<!-- ACHIEVEMENTS -->
<section id="achievements">
<h2>Achievements & Certificates</h2>

<div class="grid">

    <div class="card">
        <img src="https://images.unsplash.com/photo-1498050108023-c5249f4df085">
        <div class="card-content">
            <h3>Web Development</h3>
            <p>Completed responsive web development training.</p>
            <div class="badge">Certificate</div>
        </div>
    </div>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1526374965328-7f61d4dc18c5">
        <div class="card-content">
            <h3>Programming Fundamentals</h3>
            <p>Logic building and coding basics mastered.</p>
            <div class="badge">Certificate</div>
        </div>
    </div>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1522202176988-66273c2fd55f">
        <div class="card-content">
            <h3>Tech for Everyone</h3>
            <p>Learned how to simplify technology for users.</p>
            <div class="badge">Certificate</div>
        </div>
    </div>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1605379399642-870262d3d051">
        <div class="card-content">
            <h3>Android Development</h3>
            <p>Basic Android UI and app development skills.</p>
            <div class="badge">Certificate</div>
        </div>
    </div>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1555949963-aa79dcee981c">
        <div class="card-content">
            <h3>Data Science</h3>
            <p>Data analysis, visualization and basics of AI.</p>
            <div class="badge">Certificate</div>
        </div>
    </div>

    <div class="card">
        <img src="https://images.unsplash.com/photo-1620712943543-bcc4688e7485">
        <div class="card-content">
            <h3>Artificial Intelligence</h3>
            <p>Introduction to AI and machine learning concepts.</p>
            <div class="badge">Certificate</div>
        </div>
    </div>

</div>
</section>

<!-- CONTACT -->
<section id="contact">
<h2>Contact Me</h2>

<div class="contact">
    <p>📞 0981787191</p>
    <p>📧 gamachudaraje89@gmail.com</p>
</div>

</section>

<script>
const texts = [
"Software Developer",
"Programming Enthusiast",
"Future Aerospace Engineer",
"Tech Innovator"
];

let i=0, j=0, isDeleting=false;

function type(){
    let current = texts[i];

    if(isDeleting) j--;
    else j++;

    document.getElementById("typing").innerHTML = current.substring(0,j);

    if(!isDeleting && j===current.length){
        isDeleting=true;
        setTimeout(type,1000);
        return;
    }

    if(isDeleting && j===0){
        isDeleting=false;
        i=(i+1)%texts.length;
    }

    setTimeout(type,100);
}

type();
</script>

</body>
</html>
