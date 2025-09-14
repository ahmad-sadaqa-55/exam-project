# exam-project
const navList = document.getElementById("navbar__list");
const sections = document.querySelectorAll("section");

function buildNav() {
  navList.innerHTML = "";
  sections.forEach(section => {
    const li = document.createElement("li");
    const a = document.createElement("a");
    a.textContent = section.getAttribute("data-nav");
    a.href = `#${section.id}`;
    a.classList.add("menu__link");
    a.addEventListener("click", e => {
      e.preventDefault();
      section.scrollIntoView({ behavior: "smooth" });
    });
    li.appendChild(a);
    navList.appendChild(li);
  });
}

sections.forEach(section => {
  section.addEventListener("mouseenter", () => {
    section.classList.add("your-active-class");
  });
  section.addEventListener("mouseleave", () => {
    section.classList.remove("your-active-class");
  });
});

buildNav();

const observer = new MutationObserver(() => {
  buildNav();
});
observer.observe(document.querySelector("main"), {
  childList: true
});
******************************************************

8html part


<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta http-equiv="X-UA-Compatible" content="ie=edge">
  <title>Manipulating the DOM</title>
  <link href="https://fonts.googleapis.com/css?family=Fira+Sans:900|Merriweather&display=swap" rel="stylesheet">
  <link href="css/styles.css" rel="stylesheet">
</head>
<body>
  <header class="page__header">
    <nav class="navbar__menu">
      <ul id="navbar__list"></ul>
    </nav>
  </header>
  <main>
    <header class="main__hero">
      <h1>Landing Page</h1>
    </header>

    <section id="section1" data-nav="Section 1" class="your-active-class">
      <div class="landing__container">
        <h2>Section 1</h2>
        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Morbi fermentum metus faucibus lectus pharetra dapibus. Suspendisse potenti.</p>
      </div>
    </section>

    <section id="section2" data-nav="Section 2">
      <div class="landing__container">
        <h2>Section 2</h2>
        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Morbi fermentum metus faucibus lectus pharetra dapibus. Suspendisse potenti.</p>
      </div>
    </section>

    <section id="section3" data-nav="Section 3">
      <div class="landing__container">
        <h2>Section 3</h2>
        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Morbi fermentum metus faucibus lectus pharetra dapibus. Suspendisse potenti.</p>
      </div>
    </section>

    <section id="section4" data-nav="Section 4">
      <div class="landing__container">
        <h2>Section 4</h2>
        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Morbi fermentum metus faucibus lectus pharetra dapibus. Suspendisse potenti.</p>
      </div>
    </section>

    <section id="section5" data-nav="Section 5">
      <div class="landing__container">
        <h2>Section 5</h2>
        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Morbi fermentum metus faucibus lectus pharetra dapibus. Suspendisse potenti.</p>
      </div>
    </section>

    <section id="section6" data-nav="Section 6">
      <div class="landing__container">
        <h2>Section 6</h2>
        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Morbi fermentum metus faucibus lectus pharetra dapibus. Suspendisse potenti.</p>
      </div>
    </section>
  </main>

  <button onclick="topFunction()" id="myBtn" title="Go to top">Top</button>

  <footer class="page__footer">
    <p>&copy; Udacity</p>
  </footer>

  <script src="js/app.js"></script>
</body>
</html>
