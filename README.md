<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MOHA STORE</title>

<style>
body {
    font-family: Arial;
    margin: 0;
    background: #f4f4f4;
}

header {
    background: black;
    color: white;
    text-align: center;
    padding: 20px;
}

.products {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    padding: 20px;
}

.card {
    background: white;
    width: 250px;
    margin: 15px;
    border-radius: 10px;
    box-shadow: 0 4px 10px rgba(0,0,0,0.1);
    text-align: center;
    padding: 15px;
}

.card img {
    width: 100%;
    border-radius: 10px;
}

button {
    background: #00bcd4;
    color: white;
    border: none;
    padding: 10px;
    margin-top: 10px;
    cursor: pointer;
    border-radius: 5px;
}

button:hover {
    background: #0097a7;
}
</style>

</head>
<body>

<header>
    <h1>MOHA STORE 💰</h1>
    <p>Best Products Online</p>
</header>

<div class="products">

    <div class="card">
        <img src="https://picsum.photos/200" alt="Product">
        <h3>Men Outfit 🔥</h3>
        <p>$25</p>
        <a href="https://your-affiliate-link.com">
            <button>Buy Now</button>
        </a>
    </div>

    <div class="card">
        <img src="https://picsum.photos/201" alt="Product">
        <h3>Watch ⌚</h3>
        <p>$15</p>
        <a href="https://your-affiliate-link.com">
            <button>Buy Now</button>
        </a>
    </div>

</div>

</body>
</html>
