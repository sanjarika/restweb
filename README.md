# Ex.05 Complex Problem: Restaurant Website
## Date: 05/11/2026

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
Publish the website in Localhost.

## PROGRAM:

```
administration.html
       <!DOCTYPE html>
<html>
<head>
    <title>Admin Dashboard - Spice Route</title>
    <link rel="stylesheet" href="style.css">
</head>

<body class="sr-page">

<!-- Header -->
<header class="sr-header">
    <div class="sr-logo">SPICE ROUTE</div>

    <nav class="sr-nav">
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="admin.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>
</header>

<!-- Page Heading -->
<section class="sr-banner">
    <h1>Admin Dashboard</h1>
    <p>Welcome to Spice Route Administration</p>
</section>

<!-- Dashboard -->
<main class="sr-container">

    <!-- Statistics -->
    <section class="sr-stats">

        <div class="sr-stat-card">
            <h3>Total Food Items</h3>
            <p id="totalFood">0</p>
        </div>

        <div class="sr-stat-card">
            <h3>Total Orders</h3>
            <p>25</p>
        </div>

        <div class="sr-stat-card">
            <h3>Customers</h3>
            <p>40</p>
        </div>

    </section>

    <!-- Add Food Form -->
    <section class="sr-card">

        <h2>Add New Food Item</h2>

        <form class="sr-form" id="foodForm">

            <input type="text" id="foodName"
                   placeholder="Enter Food Name" required>

            <input type="number" id="foodPrice"
                   placeholder="Enter Food Price" min="1" required>

            <input type="url" id="foodImage"
                   placeholder="Enter Image URL (optional)">

            <button type="submit" class="sr-btn">
                Add Food Item
            </button>

        </form>

    </section>

    <!-- Food Management -->
    <section class="sr-food-list">

        <h2>Food Management</h2>

        <div id="foodItems"></div>

    </section>

</main>

<!-- Footer -->
<footer class="sr-footer">
    © 2026 Spice Route Restaurant. All Rights Reserved.
</footer>

<script>

// Load saved food items
let foods = JSON.parse(localStorage.getItem("spiceFoods")) || [];

function displayFoods() {

    let foodList = document.getElementById("foodItems");

    foodList.innerHTML = "";

    foods.forEach(function(food, index) {

        let item = document.createElement("div");
        item.className = "sr-food-item";

        let details = document.createElement("span");
        details.textContent = food.name + " - ₹" + food.price;

        let deleteBtn = document.createElement("button");
        deleteBtn.textContent = "Delete";
        deleteBtn.className = "sr-delete";

        deleteBtn.onclick = function() {
            deleteFood(index);
        };

        item.appendChild(details);
        item.appendChild(deleteBtn);

        foodList.appendChild(item);

    });

    document.getElementById("totalFood").textContent = foods.length;

}

// Add new food
document.getElementById("foodForm").addEventListener("submit",
function(event) {

    event.preventDefault();

    let name = document.getElementById("foodName").value;
    let price = document.getElementById("foodPrice").value;
    let image = document.getElementById("foodImage").value;

    foods.push({
        name: name,
        price: price,
        image: image
    });

    localStorage.setItem("spiceFoods", JSON.stringify(foods));

    displayFoods();

    document.getElementById("foodForm").reset();

    alert("Food item added successfully!");

});

// Delete food
function deleteFood(index) {

    foods.splice(index, 1);

    localStorage.setItem("spiceFoods", JSON.stringify(foods));

    displayFoods();

}

displayFoods();

</script>

</body>
</html>
 contact.html
<!DOCTYPE html>
<html>
<head>
    <title>Contact Us - Spice Route</title>
    <link rel="stylesheet" href="style.css">
</head>

<body class="sr-page">

<!-- Header -->
<header class="sr-header">

    <div class="sr-logo">SPICE ROUTE</div>

    <nav class="sr-nav">
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="admin.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>

</header>

<!-- Page Heading -->
<section class="sr-banner">

    <h1>Contact Us</h1>
    <p>We would love to hear from you!</p>

</section>

<!-- Contact Section -->
<main class="sr-container">

    <!-- Contact Details -->
    <section class="sr-card">

        <h2>Get In Touch</h2>

        <div class="sr-contact-info">

            <p>📧 Email: your-email@gmail.com</p>

            <p>📞 Phone: Your Contact Number</p>

            <p>📍 Location: Chennai, Tamil Nadu</p>

        </div>

    </section>

    <!-- Feedback Form -->
    <section class="sr-card">

        <h2>Send Your Feedback</h2>

        <form class="sr-form" id="feedbackForm">

            <input type="text"
                   placeholder="Your Name"
                   required>

            <input type="email"
                   placeholder="Your Email"
                   required>

            <textarea
                placeholder="Your Message"
                required></textarea>

            <button type="submit" class="sr-btn">
                Submit Feedback
            </button>

        </form>

    </section>

</main>

<!-- Footer -->
<footer class="sr-footer">

    © 2026 Spice Route Restaurant. All Rights Reserved.

</footer>

<script>

document.getElementById("feedbackForm").addEventListener(
    "submit", function(event) {

        event.preventDefault();

        alert("Thank you for your feedback!");

        document.getElementById("feedbackForm").reset();

    }
);

</script>

</body>
</html>
index.html
   <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Spice Route | Indian Restaurant</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <header>
        <h1>SPICE ROUTE</h1>

        <nav>
            <a href="index.html">Home</a>
            <a href="menu.html">Menu</a>
            <a href="administration.html">Administration</a>
            <a href="contact.html">Contact Us</a>
        </nav>
    </header>

    <section class="hero">
        <div class="hero-content">
            <p class="tagline">WELCOME TO SPICE ROUTE</p>
            <h2>A Taste of<br>Traditional India</h2>
            <p>
                Discover the authentic flavours of Indian cuisine.
                Fresh ingredients, traditional recipes and unforgettable taste.
            </p>
            <a href="menu.html" class="btn">EXPLORE MENU</a>
        </div>
    </section>

    <section class="about">
        <p class="small-heading">OUR STORY</p>
        <h2>Welcome to Our Restaurant</h2>
        <p>
            At Spice Route, we bring the richness of Indian cuisine
            to your table. From aromatic biryanis to delicious
            traditional meals, every dish is prepared with fresh
            ingredients and authentic spices.
        </p>
    </section>

    <section class="special">
        <p class="small-heading">WHAT WE OFFER</p>
        <h2>Our Specialities</h2>

        <div class="special-items">

            <div class="item">
                <h3>South Indian</h3>
                <p>Enjoy crispy dosas, soft idlis and traditional meals.</p>
            </div>

            <div class="item">
                <h3>North Indian</h3>
                <p>Delicious curries, naan and flavourful biryanis.</p>
            </div>

            <div class="item">
                <h3>Indian Desserts</h3>
                <p>Complete your meal with our traditional sweets.</p>
            </div>

        </div>
    </section>

    <footer>
        <p>© 2026 Spice Route | Designed by Sanjarika V</p>
    </footer>

</body>
</html>
 menu.html
 <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Our Menu | Spice Route</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>SPICE ROUTE</h1>
    <nav>
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>
</header>

<section class="menu-banner">
    <h2>Our Delicious Menu</h2>
    <p>Discover the authentic taste of India</p>
</section>

<section class="menu-section">

    <div class="food-container">

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1565557623262-b51c2513a641?w=500" alt="Biryani">
            <h3>Chicken Biryani</h3>
            <p>₹220</p>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1589301760014-d929f3979dbc?w=500" alt="Dosa">
            <h3>Masala Dosa</h3>
            <p>₹90</p>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1631452180519-c014fe946bc7?w=500" alt="Paneer">
            <h3>Paneer Butter Masala</h3>
            <p>₹180</p>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1626082927389-6cd097cdc6ec?w=500" alt="Chicken">
            <h3>Chicken Curry</h3>
            <p>₹200</p>
        </div>

        <div class="food-card">
            <img src="https://images.slurrp.com/prodrich_article/y8yhvhlzok.webp?height=675&impolicy=slurrp-20210601&width=1200" alt="Butter Naan">
            <h3>Butter Naan</h3>
            <p>₹50</p>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1603894584373-5ac82b2ae398?w=500" alt="Indian curry">
            <h3>Veg Curry</h3>
            <p>₹150</p>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1567337710282-00832b415979?w=500" alt="Thali">
            <h3>South Indian Thali</h3>
            <p>₹160</p>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1601050690597-df0568f70950?w=500" alt="Samosa">
            <h3>Samosa</h3>
            <p>₹30</p>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1589302168068-964664d93dc0?w=500" alt="Fried rice">
            <h3>Veg Fried Rice</h3>
            <p>₹130</p>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1606491956689-2ea866880c84?w=500" alt="Idli">
            <h3>Idli Sambar</h3>
            <p>₹60</p>
        </div>

        <div class="food-card">
            <img src="https://images.unsplash.com/photo-1482049016688-2d3e1b311543?w=500" alt="Sandwich">
            <h3>Veg Sandwich</h3>
            <p>₹100</p>
        </div>

        <div class="food-card">
            <img src="https://www.diasporaco.com/cdn/shop/articles/DiasporaCo_Sept2023Holiday_Day2_300ppi_MelatiCitrawireja__5_1200x1200.jpg?v=1753096114" alt="Gulab Jamun">
            <h3>Indian Dessert</h3>
            <p>₹80</p>
        </div>

    </div>
</section>

<footer>
    <p>© 2026 Spice Route | Designed by Sanjarika V</p>
</footer>

</body>
</html>
  style.css
  * {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background-color: #fff8ed;
    color: #333;
}

/* Header */

header {
    background-color: #8b2e24;
    color: white;
    padding: 22px 6%;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

header h1 {
    font-size: 27px;
    letter-spacing: 3px;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 20px;
    font-size: 14px;
    font-weight: bold;
}

nav a:hover {
    color: #f5c15d;
}

/* Hero */

.hero {
    min-height: 480px;
    background: linear-gradient(rgba(0,0,0,0.55), rgba(0,0,0,0.55)),
    url("https://images.unsplash.com/photo-1546833999-b9f581a1996d?w=1600");
    background-size: cover;
    background-position: center;
    display: flex;
    align-items: center;
    padding: 60px 10%;
    color: white;
}

.hero-content {
    max-width: 600px;
}

.tagline, .small-heading {
    color: #d99c32;
    font-weight: bold;
    letter-spacing: 3px;
    margin-bottom: 15px;
}

.hero h2 {
    font-size: 52px;
    margin-bottom: 20px;
}

.hero-content > p:not(.tagline) {
    font-size: 17px;
    line-height: 1.8;
    margin-bottom: 25px;
}

.btn {
    display: inline-block;
    background-color: #e5a52e;
    color: #222;
    padding: 14px 25px;
    text-decoration: none;
    font-weight: bold;
    border-radius: 4px;
}

/* About */

.about {
    text-align: center;
    padding: 65px 12%;
}

.about h2, .special h2 {
    color: #8b2e24;
    font-size: 32px;
    margin-bottom: 20px;
}

.about p:last-child {
    font-size: 17px;
    line-height: 1.8;
}

/* Specialities */

.special {
    text-align: center;
    padding: 55px 8%;
    background-color: #f7ebd7;
}

.special-items {
    display: flex;
    gap: 25px;
    margin-top: 30px;
}

.item {
    background-color: white;
    padding: 30px 20px;
    border-radius: 10px;
    flex: 1;
    box-shadow: 0 4px 12px rgba(0,0,0,0.1);
}

.item h3 {
    color: #315b3a;
    margin-bottom: 15px;
}

.item p {
    line-height: 1.7;
}

/* Footer */

footer {
    background-color: #315b3a;
    color: white;
    padding: 22px;
    text-align: center;
}

@media (max-width: 700px) {
    header {
        flex-direction: column;
        gap: 18px;
    }

    nav {
        display: flex;
        flex-wrap: wrap;
        justify-content: center;
        gap: 12px;
    }

    nav a {
        margin: 0;
    }

    .hero h2 {
        font-size: 38px;
    }

    .special-items {
        flex-direction: column;
    }
}

/* Menu Page */

.menu-banner {
    background-color: #8b2e24;
    color: white;
    text-align: center;
    padding: 65px 20px;
}

.menu-banner h2 {
    font-size: 38px;
    margin-bottom: 12px;
}

.menu-banner p {
    font-size: 17px;
}

.menu-section {
    padding: 50px 8%;
}

.food-container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 28px;
}

.food-card {
    background-color: white;
    text-align: center;
    border-radius: 12px;
    overflow: hidden;
    box-shadow: 0 4px 12px rgba(0,0,0,0.12);
    padding-bottom: 20px;
}

.food-card img {
    width: 100%;
    height: 210px;
    object-fit: cover;
}

.food-card h3 {
    color: #315b3a;
    margin: 15px 5px 8px;
}

.food-card p {
    color: #8b2e24;
    font-weight: bold;
    font-size: 18px;
}

@media (max-width: 700px) {
    .food-container {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (max-width: 450px) {
    .food-container {
        grid-template-columns: 1fr;
    }
}

/* Administration Page */
.admin-section {
    padding: 50px 8%;
}

.admin-container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 30px;
}

.admin-card {
    background: white;
    text-align: center;
    padding-bottom: 20px;
    border-radius: 12px;
    overflow: hidden;
    box-shadow: 0 4px 12px rgba(0,0,0,0.12);
}

.admin-card img {
    width: 100%;
    height: 260px;
    object-fit: cover;
}

.admin-card h3 {
    color: #315b3a;
    margin: 15px 5px 8px;
}

.admin-card p {
    color: #8b2e24;
    font-weight: bold;
}

@media (max-width: 700px) {
    .admin-container {
        grid-template-columns: repeat(2, 1fr);
    }
}

/* =================================
   SPICE ROUTE - ADMIN & CONTACT
================================= */

.sr-page {
    background-color: #FFF8EC;
    color: #333;
    font-family: Arial, sans-serif;
    margin: 0;
}

/* Header */

.sr-header {
    background-color: #842525;
    color: white;
    padding: 18px 5%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
}

.sr-logo {
    font-size: 25px;
    font-weight: bold;
    letter-spacing: 2px;
}

.sr-nav {
    display: flex;
    gap: 25px;
    flex-wrap: wrap;
}

.sr-nav a {
    color: white;
    text-decoration: none;
    font-size: 14px;
    font-weight: bold;
}

.sr-nav a:hover {
    color: #E9AD32;
}

/* Page heading */

.sr-banner {
    background-color: #842525;
    color: white;
    text-align: center;
    padding: 35px 15px;
}

.sr-banner h1 {
    margin: 0 0 10px;
    font-size: 30px;
}

.sr-banner p {
    margin: 0;
}

/* Main content */

.sr-container {
    max-width: 1100px;
    margin: 35px auto;
    padding: 0 20px;
}

/* Dashboard statistics */

.sr-stats {
    display: flex;
    justify-content: center;
    gap: 22px;
    flex-wrap: wrap;
    margin-bottom: 35px;
}

.sr-stat-card {
    background: white;
    width: 190px;
    padding: 22px;
    text-align: center;
    border-radius: 10px;
    box-shadow: 0 3px 10px rgba(0,0,0,0.1);
    border-bottom: 4px solid #E9AD32;
}

.sr-stat-card h3 {
    color: #315C43;
    margin: 5px 0;
}

.sr-stat-card p {
    font-size: 27px;
    font-weight: bold;
    color: #842525;
    margin: 10px 0;
}

/* Content cards */

.sr-card {
    background: white;
    max-width: 550px;
    margin: 25px auto;
    padding: 25px;
    border-radius: 10px;
    box-shadow: 0 3px 12px rgba(0,0,0,0.08);
}

.sr-card h2 {
    color: #842525;
    text-align: center;
    margin-top: 0;
}

/* Form elements */

.sr-form input,
.sr-form textarea {
    width: 100%;
    padding: 12px;
    margin: 9px 0;
    border: 1px solid #ccc;
    border-radius: 5px;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
    font-size: 14px;
}

.sr-form textarea {
    height: 110px;
    resize: vertical;
}

.sr-form input:focus,
.sr-form textarea:focus {
    outline: none;
    border-color: #842525;
}

/* Buttons */

.sr-btn {
    background-color: #E9AD32;
    color: #38251A;
    border: none;
    padding: 12px 25px;
    border-radius: 5px;
    font-weight: bold;
    cursor: pointer;
    margin-top: 12px;
}

.sr-btn:hover {
    background-color: #d49720;
}

/* Food management */

.sr-food-list {
    background: white;
    padding: 22px;
    border-radius: 10px;
    margin: 30px auto;
    box-shadow: 0 3px 12px rgba(0,0,0,0.08);
}

.sr-food-list h2 {
    text-align: center;
    color: #842525;
}

.sr-food-item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 13px;
    border-bottom: 1px solid #eee;
    gap: 10px;
}

.sr-delete {
    background: #842525;
    color: white;
    border: none;
    padding: 7px 12px;
    border-radius: 4px;
    cursor: pointer;
}

/* Contact information */

.sr-contact-info {
    background: #F5E8D2;
    padding: 20px;
    text-align: center;
    border-radius: 8px;
    line-height: 2;
    margin-bottom: 25px;
}

.sr-contact-info p {
    margin: 5px;
}

/* Footer */

.sr-footer {
    background-color: #842525;
    color: white;
    text-align: center;
    padding: 18px;
    margin-top: 45px;
    font-size: 14px;
}

/* Responsive design */

@media (max-width: 600px) {
    .sr-header {
        flex-direction: column;
        gap: 15px;
    }

    .sr-nav {
        justify-content: center;
        gap: 15px;
    }

    .sr-stats {
        flex-direction: column;
        align-items: center;
    }

    .sr-stat-card {
        width: 80%;
    }

    .sr-food-item {
        flex-wrap: wrap;
    }
}
```
## OUTPUT:
<img width="1917" height="957" alt="Screenshot 2026-12-07 110333" src="https://github.com/user-attachments/assets/987be4bf-462b-4b17-a3b9-9a9199b18e29" />
<img width="1911" height="837" alt="Screenshot 2026-12-07 110405" src="https://github.com/user-attachments/assets/8b39fddd-9028-43cc-9076-1e38594212d0" />
<img width="1886" height="905" alt="Screenshot 2026-12-07 110417" src="https://github.com/user-attachments/assets/29d7586a-78c2-420d-805c-e75906f7290d" />
<img width="1917" height="872" alt="Screenshot 2026-12-07 110433" src="https://github.com/user-attachments/assets/63c479a3-e99f-457e-817b-7a5c822b7871" />
<img width="1900" height="980" alt="image" src="https://github.com/user-attachments/assets/cd8ef81d-16dc-4eaa-8b46-a14061e394fa" />
<img width="1896" height="387" alt="image" src="https://github.com/user-attachments/assets/47a02ffd-a66c-4fa2-9959-4529877aca9d" />


## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
