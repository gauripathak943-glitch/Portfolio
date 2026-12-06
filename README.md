# Portfolio

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Kush Pathak | Web Developer</title>

<style>
/* THEME VARIABLES */
:root {
    --bg: #080e1c;
    --header: #10192a;
    --card: #142238;
    --text: #ffffff;
    --muted: #cbd5e1;
    --accent: #38bdf8;
    --border: #263b58;
}

body.light {
    --bg: #f1f5f9;
    --header: #ffffff;
    --card: #ffffff;
    --text: #172033;
    --muted: #475569;
    --accent: #0284c7;
    --border: #cbd5e1;
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    font-family: 'Segoe UI', sans-serif;
    background: var(--bg);
    color: var(--text);
    transition: background 0.3s, color 0.3s;
}

/* NAVBAR */
header {
    width: 100%;
    padding: 20px 8%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: var(--header);
    position: fixed;
    top: 0;
    z-index: 1000;
    transition: 0.3s;
}

.logo {
    font-size: 25px;
    font-weight: bold;
    color: var(--accent);
}

nav {
    display: flex;
    align-items: center;
    gap: 22px;
}

nav a {
    color: var(--text);
    text-decoration: none;
    transition: 0.3s;
}

nav a:hover {
    color: var(--accent);
}

/* THEME BUTTON */
#theme-toggle {
    background: var(--accent);
    color: white;
    border: none;
    padding: 10px 16px;
    border-radius: 25px;
    cursor: pointer;
    font-size: 15px;
    font-weight: bold;
    transition: 0.3s;
}

#theme-toggle:hover {
    transform: scale(1.08);
}

/* HERO */
.hero {
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 120px 10% 60px;
    text-align: center;
    background: linear-gradient(
        135deg,
        var(--bg),
        var(--card)
    );
}

.hero h3 {
    color: var(--accent);
    font-size: 22px;
    margin-bottom: 15px;
}

.hero h1 {
    font-size: 55px;
    margin-bottom: 15px;
}

.hero h2 {
    color: var(--accent);
    font-size: 28px;
    margin-bottom: 20px;
}

.hero p {
    max-width: 650px;
    color: var(--muted);
    line-height: 1.8;
    margin: auto;
}

.btn {
    display: inline-block;
    margin-top: 30px;
    padding: 13px 30px;
    background: var(--accent);
    color: white;
    border-radius: 30px;
    text-decoration: none;
    font-weight: bold;
    transition: 0.3s;
}

.btn:hover {
    transform: translateY(-4px);
}

/* SECTIONS */
section {
    padding: 90px 10%;
}

.section-title {
    text-align: center;
    font-size: 36px;
    margin-bottom: 45px;
}

.section-title span {
    color: var(--accent);
}

/* ABOUT */
.about {
    text-align: center;
}

.about p {
    max-width: 750px;
    margin: auto;
    color: var(--muted);
    line-height: 1.9;
    font-size: 17px;
}

/* EDUCATION */
.education-card {
    max-width: 600px;
    margin: auto;
    padding: 30px;
    background: var(--card);
    border-radius: 15px;
    border-left: 4px solid var(--accent);
    text-align: center;
}

.education-card h3 {
    color: var(--accent);
    margin-bottom: 12px;
}

/* SKILLS */
.skills-container {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 20px;
}

.skill {
    background: var(--card);
    color: var(--text);
    padding: 20px 35px;
    border-radius: 12px;
    border: 1px solid var(--border);
    transition: 0.3s;
}

.skill:hover {
    background: var(--accent);
    color: white;
    transform: translateY(-7px);
}

/* PROJECTS */
.projects-container {
    display: grid;
    grid-template-columns: repeat(
        auto-fit,
        minmax(230px, 1fr)
    );
    gap: 25px;
}

.project-card {
    background: var(--card);
    padding: 30px;
    border-radius: 15px;
    text-align: center;
    border: 1px solid var(--border);
    transition: 0.3s;
}

.project-card:hover {
    transform: translateY(-10px);
}

.project-card h3 {
    color: var(--accent);
    margin-bottom: 15px;
}

.project-card p {
    color: var(--muted);
    line-height: 1.6;
}

/* CONTACT */
.contact {
    text-align: center;
}

.contact p {
    color: var(--muted);
    margin-bottom: 15px;
}

/* FOOTER */
footer {
    background: var(--header);
    text-align: center;
    padding: 25px;
    color: var(--muted);
}

/* RESPONSIVE */
@media(max-width: 768px) {
    header {
        flex-direction: column;
        gap: 15px;
    }

    nav {
        justify-content: center;
        flex-wrap: wrap;
        gap: 12px;
    }

    nav a {
        font-size: 13px;
    }

    .hero h1 {
        font-size: 38px;
    }

    .hero h2 {
        font-size: 21px;
    }

    section {
        padding: 75px 7%;
    }
}
</style>
</head>

<body>

<!-- NAVBAR -->
<header>
    <div class="logo">KUSH PATHAK.</div>

    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#education">Education</a>
        <a href="#skills">Skills</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>

        <button id="theme-toggle" onclick="toggleTheme()">
            ☀️ Light Mode
        </button>
    </nav>
</header>

<!-- HOME -->
<section class="hero" id="home">
    <div>
        <h3>Hello, I'm</h3>
        <h1>Kush Pathak</h1>
        <h2>Web Developer</h2>

        <p>
            I am a BCA student at VSSD College,
            passionate about web development,
            designing modern websites and learning
            new technologies.
        </p>

        <a href="#about" class="btn">
            Explore My Portfolio
        </a>
    </div>
</section>

<!-- ABOUT -->
<section class="about" id="about">
    <h2 class="section-title">
        About <span>Me</span>
    </h2>

    <p>
        My name is Kush Pathak. I am currently
        pursuing Bachelor of Computer Applications
        (BCA) at VSSD College.

        I am interested in web development and
        technology. I enjoy creating attractive,
        responsive and user-friendly websites.
        My goal is to become a professional web
        developer.
    </p>
</section>

<!-- EDUCATION -->
<section id="education">
    <h2 class="section-title">
        My <span>Education</span>
    </h2>

    <div class="education-card">
        <h3>Bachelor of Computer Applications</h3>
        <h2>BCA</h2>
        <p>VSSD College</p>
        <p>Currently Pursuing</p>
    </div>
</section>

<!-- SKILLS -->
<section id="skills">
    <h2 class="section-title">
        My <span>Skills</span>
    </h2>

    <div class="skills-container">
        <div class="skill">HTML</div>
        <div class="skill">CSS</div>
        <div class="skill">JavaScript</div>
        <div class="skill">Responsive Design</div>
        <div class="skill">Web Development</div>
    </div>
</section>

<!-- PROJECTS -->
<section id="projects">
    <h2 class="section-title">
        My <span>Projects</span>
    </h2>

    <div class="projects-container">

        <div class="project-card">
            <h3>Portfolio Website</h3>
            <p>
                A personal portfolio website
                created using HTML and CSS.
            </p>
        </div>

        <div class="project-card">
            <h3>Web Design</h3>
            <p>
                Creative and responsive web
                design experiments.
            </p>
        </div>

        <div class="project-card">
            <h3>Coming Soon</h3>
            <p>
                More exciting projects
                will be added here.
            </p>
        </div>

    </div>
</section>

<!-- CONTACT -->
<section class="contact" id="contact">
    <h2 class="section-title">
        Contact <span>Me</span>
    </h2>

    <p>Interested in working together?</p>
    <p>Let's connect and create something amazing!</p>

    <a href="mailto:your-email@example.com" class="btn">
        Send Me an Email
    </a>
</section>

<!-- FOOTER -->
<footer>
    <p>© 2026 Kush Pathak | Web Developer</p>
    <p>Designed with passion ❤️</p>
</footer>

<!-- JAVASCRIPT THEME SWITCHER -->
<script>

// Get saved theme
const savedTheme = localStorage.getItem("theme");

// Apply saved theme
if (savedTheme === "light") {
    document.body.classList.add("light");
}

// Update button text
function updateButton() {
    const button = document.getElementById("theme-toggle");

    if (document.body.classList.contains("light")) {
        button.innerHTML = "🌙 Dark Mode";
    } else {
        button.innerHTML = "☀️ Light Mode";
    }
}

updateButton();

// Toggle theme
function toggleTheme() {

    document.body.classList.toggle("light");

    if (document.body.classList.contains("light")) {
        localStorage.setItem("theme", "light");
    } else {
        localStorage.setItem("theme", "dark");
    }

    updateButton();
}

// Welcome message
console.log("Welcome to Kush Pathak's Portfolio!");

</script>

</body>
</html>

