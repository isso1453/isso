<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<title>Ismail Mesut Gilik</title>
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700&family=Pacifico&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:opsz,wght,FILL,GRAD@24,600,0,0" />
<style>
body {
  margin: 0;
  font-family: 'Montserrat', sans-serif;
  background: linear-gradient(135deg, #000010, #001020);
  color: #fff;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 40px 20px;
  font-weight: 600;
}

/* HEADER */
.header {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
  gap: 40px;
  max-width: 1200px;
  width: 100%;
}

.text-container {
  max-width: 600px;
}

.name {
  font-size: 3rem;
  letter-spacing: 2px;
  margin: 0;
  line-height: 1.3;
  font-weight: 700;
  font-family: 'Montserrat', sans-serif;
}

.name-1 {
  color: #00ffff;
  font-weight: 700;
}

.icon-container {
  margin-top: 15px;
  display: flex;
  align-items: center;
  gap: 10px;
}

.material-symbols-outlined {
  font-size: 2rem;
  color: #00ffff;
  font-variation-settings: 'wght' 600;
}

.webentwicklung {
  font-size: 1.1rem;
  color: #ccc;
  font-weight: 600;
}

.profil-bild {
  width: 280px;
  height: 280px;
  object-fit: cover;
  border-radius: 50%;
  border: 3px solid #00ffff33;
  box-shadow: 0 0 20px #00ffff44;
  animation: fadeIn 1s ease forwards;
  font-weight: 600;
}

@keyframes fadeIn {
  from {opacity: 0; transform: scale(0.8);}
  to {opacity: 1; transform: scale(1);}
}

/* SCROLL ANIMATION */
.scroll-animate {
  opacity: 0;
  transform: translateY(50px);
  transition: opacity 0.7s cubic-bezier(.75,.21,.43,1.02), transform 0.7s cubic-bezier(.75,.21,.43,1.02);
}

.scroll-animate.show {
  opacity: 1;
  transform: translateY(0);
}

/* ÜBER MICH */
.über-section {
  margin-top: 60px;
  max-width: 800px;
  text-align: center;
}

.über {
  font-size: 1.8rem;
  margin-bottom: 10px;
  color: #00ffff;
  font-weight: 700;
}

.hallo {
  font-size: 1.1rem;
  line-height: 1.6;
  color: #ccc;
  font-weight: 600;
}

/* SKILLS */
.skill {
  margin-top: 80px;
  font-size: 2.2rem;
  color: #00ffff;
  text-shadow: 0 2px 16px #00ffff44;
  font-weight: 700;
  text-align: center;
  font-family: 'Montserrat', sans-serif;
}

.skills-table {
  margin-top: 40px;
  width: 100%;
  max-width: 900px;
  border-spacing: 0 20px;
}

.skills-table td {
  width: 50%;
  padding: 10px;
}

.skill-cell {
  display: flex;
  align-items: center;
  gap: 18px;
}

.skill-cell .logo,
.skill-cell .material-symbols-outlined {
  width: 40px;
  height: 40px;
  background: rgba(0,255,255,0.1);
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #00ffff;
  font-size: 1.5rem;
  font-variation-settings: 'wght' 600;
}

.skill-label {
  width: 110px;
  font-weight: 600;
  font-size: 1.05rem;
  font-family: 'Montserrat', sans-serif;
}

.bar-container {
  flex: 1;
  height: 30px;
  background: #111;
  border-radius: 15px;
  overflow: hidden;
  position: relative;
  box-shadow: inset 0 0 8px #00ffff33;
}

.bar-inner {
  height: 100%;
  background: linear-gradient(90deg, #00ffff, #00bfff, #00ffff88);
  transition: width 0.6s ease;
}

.bar-label {
  position: absolute;
  right: 10px;
  top: 50%;
  transform: translateY(-50%);
  color: #00ffff;
  font-weight: 700;
  font-size: 0.9rem;
}

/* PROJEKTE */
.projekte-section {
  margin-top: 100px;
  text-align: center;
  padding: 0 20px;
}

.projekte-title {
  font-size: 2.4rem;
  font-weight: 700;
  color: #00f7ff;
  margin-bottom: 50px;
  text-shadow: 0 0 20px #00f7ff44;
  font-family: 'Montserrat', sans-serif;
}

.projekte-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 40px;
  max-width: 1200px;
  margin: auto;
}

.projekt-card {
  background: rgba(20, 20, 20, 0.6);
  backdrop-filter: blur(12px);
  border: 1px solid rgba(0, 255, 255, 0.2);
  border-radius: 20px;
  padding: 20px;
  box-shadow: 0 8px 25px rgba(0, 255, 255, 0.15);
  transition: transform 0.35s ease, box-shadow 0.35s ease, border 0.35s ease;
  cursor: pointer;
}

.projekt-card:hover {
  transform: translateY(-10px) scale(1.03);
  box-shadow: 0 15px 35px rgba(0, 255, 255, 0.35);
}

.projekt-card img {
  width: 100%;
  height: 220px;
  object-fit: cover;
  border-radius: 14px;
  margin-bottom: 16px;
  transition: transform 0.4s ease;
}

.projekt-card:hover img {
  transform: scale(1.05);
}

.projekt-title {
  font-weight: 700;
  font-size: 1.2rem;
  color: #fff;
  font-family: 'Montserrat', sans-serif;
}

.projekt-desc {
  font-size: 0.95rem;
  color: #ccc;
  margin-top: 8px;
  line-height: 1.4;
  font-weight: 600;
}

/* Button */
.projekt-btn {
  display: inline-block;
  margin-top: 15px;
  padding: 10px 18px;
  border-radius: 12px;
  background: #00f7ff22;
  color: #00f7ff;
  text-decoration: none;
  font-weight: 700;
  border: 1px solid #00f7ff44;
  transition: all 0.3s ease;
  font-family: 'Montserrat', sans-serif;
}

.projekt-btn:hover {
  background: #00f7ff55;
  color: #000;
  box-shadow: 0 0 15px #00f7ff88;
}

/* FOOTER */
.portfolio-footer {
  width: 100%;
  max-width: 900px;
  margin: 60px auto 0;
  text-align: center;
  color: #fff;
  font-size: 1.15rem;
  letter-spacing: 0.04em;
  background: linear-gradient(90deg, #001c2c, #002b3d);
  border-radius: 18px;
  box-shadow: 0 4px 40px #00f7ff22;
  padding: 32px 20px;
  display: flex;
  justify-content: center;
}

.footer-inner {
  display: flex;
  flex-direction: column;
  gap: 24px;
  width: 100%;
  align-items: center;
}

.footer-row {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 14px;
  flex-wrap: wrap;
}

.footer-icon {
  font-size: 2.1rem;
  color: #00f7ff;
  background: #003b4d55;
  border-radius: 50%;
  padding: 7px 14px;
  box-shadow: 0 2px 12px #00f7ff22;
  display: flex;
  align-items: center;
  justify-content: center;
  font-variation-settings: 'wght' 600;
}

.footer-text {
  color: #fff;
  font-size: 1.15rem;
  font-weight: 600;
}

.footer-highlight {
  color: #00f7ff;
  background: #00f7ff1a;
  padding: 2px 8px;
  border-radius: 8px;
  font-weight: 700;
}

.footer-link {
  color: #00f7ff;
  font-weight: 700;
  text-decoration: none;
  margin-left: 8px;
  background: #002b3d;
  padding: 3px 12px;
  border-radius: 7px;
  transition: background 0.2s, color 0.2s;
  font-family: 'Montserrat', sans-serif;
}

.footer-link:hover {
  background: #00f7ff;
  color: #002b3d;
  text-decoration: underline;
}

/* Responsive */
@media (max-width: 768px) {
  .header { flex-direction: column; text-align: center; }
  .skills-table td { display: block; width: 100%; }
  .skill-cell { flex-direction: column; align-items: flex-start; }
  .bar-container { width: 100%; }
}

</style>
</head>
<body>

<!-- HEADER -->
<div class="header scroll-animate">
  <div class="text-container">
    <p class="name">Hi, ich bin <span class="dynamic-role"></span><br><span class="name-1">Ismail Mesut Gilik</span></p>
    <div class="icon-container">
      <span class="material-symbols-outlined" aria-label="Pfeil">east</span>
      <div class="webentwicklung">
        Praktikant als Webentwickler mit <span class="Programmierung">Fokus auf Programmierung</span>
      </div>
    </div>
  </div>
  <img class="profil-bild" src="styles/schick-foto.jpg" alt="Profilbild">
</div>

<!-- ÜBER MICH -->
<div class="über-section scroll-animate">
  <p class="über">Über mich :</p>
  <p class="hallo">
    Hallo! Ich bin Mesut, ein leidenschaftlicher Webentwickler mit Fokus auf modernes, responsives Design.
    Ich liebe es, kreative Ideen in funktionierende Websites umzusetzen. Zurzeit lerne ich ständig neue Technologien wie React, Javascript und UX/UI-Design.
  </p>
</div>

<!-- SKILLS -->
<div class="skill scroll-animate">Skills</div>
<table class="skills-table scroll-animate">
<tr>
  <td>
    <div class="skill-cell">
      <img class="logo" src="https://upload.wikimedia.org/wikipedia/commons/a/a7/React-icon.svg" alt="React Logo">
      <span class="skill-label">React</span>
      <div class="bar-container">
        <div class="bar-inner" style="width: 20%"></div>
        <span class="bar-label">20%</span>
      </div>
    </div>
  </td>
  <td>
    <div class="skill-cell">
      <img class="logo" src="https://upload.wikimedia.org/wikipedia/commons/6/61/HTML5_logo_and_wordmark.svg" alt="HTML Logo">
      <span class="skill-label">HTML5</span>
      <div class="bar-container">
        <div class="bar-inner" style="width: 80%"></div>
        <span class="bar-label">80%</span>
      </div>
    </div>
  </td>
</tr>
<tr>
  <td>
    <div class="skill-cell">
      <img class="logo" src="https://upload.wikimedia.org/wikipedia/commons/d/d5/CSS3_logo_and_wordmark.svg" alt="CSS Logo">
      <span class="skill-label">CSS3</span>
      <div class="bar-container">
        <div class="bar-inner" style="width: 70%"></div>
        <span class="bar-label">70%</span>
      </div>
    </div>
  </td>
  <td>
    <div class="skill-cell">
      <img class="logo" src="https://upload.wikimedia.org/wikipedia/commons/6/6a/JavaScript-logo.png" alt="JavaScript Logo">
      <span class="skill-label">JavaScript</span>
      <div class="bar-container">
        <div class="bar-inner" style="width: 50%"></div>
        <span class="bar-label">50%</span>
      </div>
    </div>
  </td>
</tr>
<tr>
  <td>
    <div class="skill-cell">
      <span class="material-symbols-outlined" aria-label="UX/UI Design">draw</span>
      <span class="skill-label">UX/UI Design</span>
      <div class="bar-container">
        <div class="bar-inner" style="width: 50%"></div>
        <span class="bar-label">50%</span>
      </div>
    </div>
  </td>
  <td>
    <div class="skill-cell">
      <span class="material-symbols-outlined" aria-label="Videoschnitt">videocam</span>
      <span class="skill-label">Videoschnitt</span>
      <div class="bar-container">
        <div class="bar-inner" style="width: 60%"></div>
        <span class="bar-label">60%</span>
      </div>
    </div>
  </td>
</tr>
</table>

<!-- PROJEKTE -->
<div class="projekte-section">
  <p class="projekte-title scroll-animate">🚀 Meine Projekte</p>
  <div class="projekte-grid">
    <div class="projekt-card scroll-animate">
      <img src="styles/Screenshot 2025-08-20 205002.png" alt="Projekt Schere-Stein-Papier">
      <p class="projekt-title">Schere-Stein-Papier</p>
      <p class="projekt-desc">Ein interaktives Spiel, bei dem der Spieler gegen den Computer antreten kann. Mit HTML, CSS und JavaScript umgesetzt.</p>
      <a href="06-roch-paper-scissors.html" class="projekt-btn">🔗 ansehen</a>
    </div>
    <div class="projekt-card scroll-animate">
      <img src="styles/Screenshot 2025-08-21 164553.png" alt="Projekt YouTube-Oberfläche">
      <p class="projekt-title">YouTube-Oberfläche</p>
      <p class="projekt-desc">Statische Nachbildung der YouTube-Oberfläche mit HTML und CSS. Enthalten sind Header, Sidebar und Video-Thumbnails.</p>
      <a href="youtube.html" class="projekt-btn">🔗 ansehen</a>
    </div>
  </div>
</div>

<!-- FOOTER -->
<div class="portfolio-footer scroll-animate">
  <div class="footer-inner">
    <div class="footer-row">
      <span class="footer-icon material-symbols-outlined" aria-label="Danke">emoji_people</span>
      <span class="footer-text">Vielen Dank, dass Sie mein Portfolio besucht haben.</span>
    </div>
    <div class="footer-row">
      <span class="footer-icon material-symbols-outlined" aria-label="Lightbulb">lightbulb</span>
      <span class="footer-text">
        Hochmotiviert, neue Technologien wie <span class="footer-highlight">JavaScript</span>, <span class="footer-highlight">UX/UI</span> & <span class="footer-highlight">Frameworks</span> zu lernen.
      </span>
    </div>
    <div class="footer-row">
      <span class="footer-icon material-symbols-outlined" aria-label="Handshake">handshake</span>
      <span class="footer-text">
        Fragen oder Interesse an einem Gespräch? 
        <a href="mailto:ibrahimgilik8@gmail.com" class="footer-link">Kontakt aufnehmen</a>
      </span>
    </div>
  </div>
</div>

<!-- SCRIPT -->
<script src="https://cdn.jsdelivr.net/npm/typed.js@2.0.12"></script>
<script>
const typed = new Typed(".dynamic-role", {
  strings: ["ein Webentwickler", "problemlösend", "kreativ", "neugierig", "motiviert", "bereit!"],
  typeSpeed: 110,
  backSpeed: 55,
  backDelay: 1650,
  startDelay: 600,
  loop: true,
  showCursor: false
});

// Scroll Animation - improved for initial loading and repeated scroll events
function scrollReveal() {
  const animItems = document.querySelectorAll('.scroll-animate');
  animItems.forEach(item => {
    const rect = item.getBoundingClientRect();
    if (rect.top < window.innerHeight - 80) {
      item.classList.add('show');
    } else {
      item.classList.remove('show');
    }
  });
}
window.addEventListener('scroll', scrollReveal);
window.addEventListener('resize', scrollReveal);
window.addEventListener('DOMContentLoaded', scrollReveal);
window.addEventListener('load', scrollReveal);
</script>
</body>
</html>
