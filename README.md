
<!DOCTYPE html>
<html lang="fa" dir="rtl">

<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Ghafori Pizza</title>

<style>

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background: #080808;
    color: #fff;
    font-family: Arial, sans-serif;
    min-height: 100vh;
}

/* HEADER */

header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 25px 7%;
    border-bottom: 1px solid #292929;
}

.logo {
    font-size: 25px;
    font-weight: 800;
    letter-spacing: 1px;
}

.logo span {
    color: #aaa;
}

/* LANGUAGE BUTTONS */

.languages {
    display: flex;
    gap: 10px;
}

.languages button {
    background: #171717;
    color: white;
    border: 1px solid #383838;
    padding: 10px 15px;
    border-radius: 30px;
    cursor: pointer;
    transition: .3s;
}

.languages button:hover {
    background: white;
    color: black;
}

/* MAIN SECTION */

main {
    min-height: 82vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    padding: 25px;
    animation: appear 1s ease;
}

@keyframes appear {
    from {
        opacity: 0;
        transform: translateY(25px);
    }

    to {
        opacity: 1;
        transform: translateY(0);
    }
}

/* TEXT */

h1 {
    font-size: clamp(35px, 7vw, 65px);
    font-weight: 900;
    margin-bottom: 15px;
}

h2 {
    font-size: 28px;
    color: #bdbdbd;
    margin-bottom: 18px;
}

.description {
    font-size: 17px;
    color: #999;
    margin-bottom: 20px;
}

/* PIZZA IMAGE */

.pizza {
    margin: 15px 0 30px;
}

.pizza img {
    width: 300px;
    max-width: 85vw;
    height: 300px;
    object-fit: contain;
    border-radius: 20px;
    transition: .4s;
    filter: grayscale(100%);
}

.pizza img:hover {
    filter: grayscale(0%);
    transform: scale(1.05);
}

/* START BUTTON */

.start-btn {
    background: #fff;
    color: #000;
    border: none;
    padding: 19px 40px;
    border-radius: 50px;
    font-size: 19px;
    font-weight: bold;
    cursor: pointer;
    transition: .3s;
}

.start-btn:hover {
    background: #cfcfcf;
    transform: scale(1.05);
}

/* FOOTER */

footer {
    text-align: center;
    color: #777;
    padding: 20px;
    font-size: 13px;
}

/* MOBILE */

@media(max-width:500px) {

    header {
        padding: 20px 15px;
    }

    .logo {
        font-size: 19px;
    }

    .languages button {
        padding: 9px;
        font-size: 12px;
    }

    .pizza img {
        width: 260px;
        height: 260px;
    }

}

</style>
</head>

<body>

<!-- HEADER -->

<header>

    <div class="logo">
        GHAFORI <span>PIZZA.</span>
    </div>

    <div class="languages">

        <button onclick="changeLanguage('fa')">
            🇦🇫 دری
        </button>

        <button onclick="changeLanguage('en')">
            🇬🇧 EN
        </button>

    </div>

</header>


<!-- MAIN -->

<main>

    <h1 id="welcome">
        خوش آمدید
    </h1>

    <h2 id="brand">
        به غفوری پیتزا
    </h2>

    <p class="description" id="description">
        غذای مورد علاقه خود را با سلیقه خود بسازید.
    </p>


    <!-- YOUR PIZZA IMAGE -->

    <div class="pizza">

        <img src="pizza.png" alt="Ghafori Pizza">

    </div>


    <!-- BUILD BUTTON -->

    <button class="start-btn" id="start"
        onclick="startBuilder()">

        🍕 غذای خود را بسازید

    </button>

</main>


<!-- FOOTER -->

<footer id="footer">

    GHAFORI PIZZA © 2026 — ALL RIGHTS RESERVED

</footer>


<!-- JAVASCRIPT -->

<script>

let language = "fa";

function changeLanguage(lang) {

    language = lang;

    const isFa = lang === "fa";

    document.documentElement.lang =
        isFa ? "fa" : "en";

    document.documentElement.dir =
        isFa ? "rtl" : "ltr";


    document.getElementById("welcome").innerText =
        isFa ? "خوش آمدید" : "WELCOME";

    document.getElementById("brand").innerText =
        isFa
        ? "به غفوری پیتزا"
        : "TO GHAFORI PIZZA";

    document.getElementById("description").innerText =
        isFa
        ? "غذای مورد علاقه خود را با سلیقه خود بسازید."
        : "Create your favorite food your own way.";

    document.getElementById("start").innerText =
        isFa
        ? "🍕 غذای خود را بسازید"
        : "🍕 BUILD YOUR FOOD";

}

function startBuilder() {

    alert(
        language === "fa"
        ? "بخش ساخت غذا به زودی آماده می‌شود!"
        : "Food builder coming soon!"
    );

}

</script>

</body>
</html>
