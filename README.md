# staynest-website

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>StayNest | Hotels & Homestays</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: #f5f7fa;
    color: #263238;
}

header {
    background: #123c35;
    color: white;
    padding: 20px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

header h2 {
    color: #f5c76b;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 12px;
    font-size: 14px;
}

.hero {
    text-align: center;
    padding: 85px 20px;
    background: linear-gradient(135deg, #dceee8, #f8e9ce);
}

.hero h1 {
    font-size: 38px;
    margin-bottom: 15px;
}

.hero p {
    font-size: 17px;
    margin-bottom: 25px;
}

.btn {
    background: #123c35;
    color: white;
    padding: 13px 25px;
    border: none;
    border-radius: 7px;
    text-decoration: none;
    display: inline-block;
}

section {
    padding: 45px 20px;
    text-align: center;
}

.cards {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 20px;
    margin-top: 25px;
}

.card {
    background: white;
    padding: 25px;
    border-radius: 12px;
    width: 280px;
    box-shadow: 0 3px 12px #00000012;
}

.card h3 {
    margin: 12px 0;
}

footer {
    background: #123c35;
    color: white;
    text-align: center;
    padding: 22px;
}
</style>
</head>

<body>

<header>
    <h2>StayNest</h2>
    <nav>
        <a href="#home">Home</a>
        <a href="#stays">Stays</a>
        <a href="#about">About</a>
    </nav>
</header>

<div class="hero" id="home">
    <h1>Find Your Perfect Stay</h1>
    <p>Discover comfortable hotels and beautiful homestays.</p>
    <a href="#stays" class="btn">Explore Stays</a>
</div>

<section id="stays">
    <h2>Explore Our Stays</h2>

    <div class="cards">
        <div class="card">
            <h3>🏨 Luxury Hotels</h3>
            <p>Enjoy comfort and premium hospitality.</p>
        </div>

        <div class="card">
            <h3>🏡 Beautiful Homestays</h3>
            <p>Experience a warm and homely atmosphere.</p>
        </div>

        <div class="card">
            <h3>🏔️ Mountain Retreats</h3>
            <p>Relax and enjoy peaceful mountain views.</p>
        </div>
    </div>
</section>

<section id="about">
    <h2>About StayNest</h2>
    <p>Your simple way to discover your next stay.</p>
</section>

<footer>
    <p>© 2026 StayNest. All Rights Reserved.</p>
</footer>

</body>
</html>

