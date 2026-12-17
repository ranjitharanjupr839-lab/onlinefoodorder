# onlinefoodorder
An Online Food Ordering System is a web-based or mobile application that allows customers to browse restaurant menus, select food items, place orders, and make payments online. It provides a convenient way to order food without visiting a restaurant.
Log in
Sign up for free
online food order description

Online Food Ordering System – Description

An Online Food Ordering System is a web-based or mobile application that allows customers to browse restaurant menus, select food items, place orders, and make payments online. It provides a convenient way to order food without visiting a restaurant.

Customers can register or log in, view available food items, add items to their shopping cart, choose their preferred delivery address, and confirm their orders. The system allows restaurants to manage food menus, update prices, receive customer orders, and track order status.

Main Features:

User registration and login.

Browse food items and categories.

Search for food items.

Add or remove items from the cart.

Place food orders online.

Online and cash-on-delivery payment options.

Track order status.

Admin management of users, food items, and orders.

Order history and customer feedback.

Objective:

The main objective of the Online Food Ordering System is to make food ordering simple, fast, convenient, and efficient for customers while helping restaurants manage their orders effectively.

<!DOCTYPE html>
<html>
<head>
    <title>Online Food Ordering</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>Online Food Ordering System</h1>
    <p>Order your favourite food online!</p>
</header>

<h2>Our Food Menu</h2>

<div class="menu">
    <div class="food">
        <h3>Pizza</h3>
        <p>Price: ₹150</p>
        <button onclick="addToCart('Pizza',150)">
            Add to Cart
        </button>
    </div>

    <div class="food">
        <h3>Burger</h3>
        <p>Price: ₹100</p>
        <button onclick="addToCart('Burger',100)">
            Add to Cart
        </button>
    </div>

    <div class="food">
        <h3>Biryani</h3>
        <p>Price: ₹180</p>
        <button onclick="addToCart('Biryani',180)">
            Add to Cart
        </button>
    </div>

    <div class="food">
        <h3>Sandwich</h3>
        <p>Price: ₹80</p>
        <button onclick="addToCart('Sandwich',80)">
            Add to Cart
        </button>
    </div>
</div>

<h2>Shopping Cart</h2>

<ul id="cart"></ul>

<h3>Total: ₹<span id="total">0</span></h3>

<button onclick="placeOrder()">Place Order</button>

<script src="script.js"></script>

</body>
</html>
