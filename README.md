<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>StickerHub - Premium Stickers</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            line-height: 1.6;
            color: #333;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Header */
        header {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            padding: 1rem 0;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 20px rgba(0,0,0,0.1);
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 2rem;
            font-weight: bold;
            color: #667eea;
            text-decoration: none;
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        .nav-links a {
            text-decoration: none;
            color: #333;
            font-weight: 500;
            transition: color 0.3s;
        }

        .nav-links a:hover {
            color: #667eea;
        }

        .cart-btn {
            background: #667eea;
            color: white;
            padding: 0.8rem 1.5rem;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            font-weight: 500;
            transition: all 0.3s;
        }

        .cart-btn:hover {
            background: #5a67d8;
            transform: translateY(-2px);
        }

        /* Hero Section */
        .hero {
            padding: 120px 0 80px;
            text-align: center;
            color: white;
        }

        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 1rem;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }

        .hero p {
            font-size: 1.3rem;
            margin-bottom: 2rem;
            opacity: 0.9;
        }

        .cta-btn {
            background: #ff6b6b;
            color: white;
            padding: 1rem 2.5rem;
            border: none;
            border-radius: 50px;
            font-size: 1.2rem;
            cursor: pointer;
            transition: all 0.3s;
            text-decoration: none;
            display: inline-block;
        }

        .cta-btn:hover {
            background: #ff5252;
            transform: translateY(-3px);
            box-shadow: 0 10px 30px rgba(255, 107, 107, 0.4);
        }

        /* Stickers Grid */
        .stickers-section {
            padding: 80px 0;
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
        }

        .section-title {
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 3rem;
            color: #333;
        }

        .stickers-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
            margin-top: 2rem;
        }

        .sticker-card {
            background: white;
            border-radius: 20px;
            overflow: hidden;
            box-shadow: 0 10px 40px rgba(0,0,0,0.1);
            transition: all 0.3s;
            cursor: pointer;
            position: relative;
        }

        .sticker-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 60px rgba(0,0,0,0.2);
        }

        .sticker-image {
            width: 100%;
            height: 250px;
            object-fit: cover;
            transition: transform 0.3s;
        }

        .sticker-card:hover .sticker-image {
            transform: scale(1.05);
        }

        .sticker-info {
            padding: 1.5rem;
        }

        .sticker-name {
            font-size: 1.3rem;
            font-weight: bold;
            margin-bottom: 0.5rem;
            color: #333;
        }

        .sticker-price {
            font-size: 1.5rem;
            color: #667eea;
            font-weight: bold;
            margin-bottom: 1rem;
        }

        .add-to-cart {
            width: 100%;
            background: linear-gradient(45deg, #667eea, #764ba2);
            color: white;
            border: none;
            padding: 0.8rem;
            border-radius: 10px;
            font-size: 1rem;
            cursor: pointer;
            transition: all 0.3s;
        }

        .add-to-cart:hover {
            transform: scale(1.05);
        }

        /* Footer */
        footer {
            background: #333;
            color: white;
            text-align: center;
            padding: 3rem 0 1rem;
        }

        .social-links {
            margin: 2rem 0;
        }

        .social-links a {
            color: white;
            font-size: 1.5rem;
            margin: 0 1rem;
            transition: color 0.3s;
        }

        .social-links a:hover {
            color: #667eea;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .nav-links {
                display: none;
            }

            .hero h1 {
                font-size: 2.5rem;
            }

            .stickers-grid {
                grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
                gap: 1.5rem;
            }
        }

        /* Cart Modal */
        .cart-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.8);
            z-index: 2000;
            backdrop-filter: blur(5px);
        }

        .cart-content {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background: white;
            padding: 2rem;
            border-radius: 20px;
            max-width: 500px;
            width: 90%;
            max-height: 80vh;
            overflow-y: auto;
        }

        .close-cart {
            position: absolute;
            top: 1rem;
            right: 1.5rem;
            font-size: 2rem;
            cursor: pointer;
            color: #666;
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <nav class="container">
            <a href="#" class="logo">🦄 StickerHub</a>
            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#stickers">Stickers</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
            <button class="cart-btn" onclick="toggleCart()">🛒 Cart (0)</button>
        </nav>
    </header>

    <!-- Hero Section -->
    <section id="home" class="hero">
        <div class="container">
            <h1>Sticker Paradise</h1>
            <p>Discover the cutest, coolest, and most unique stickers for your world!</p>
            <a href="#stickers" class="cta-btn">Shop Now</a>
        </div>
    </section>

    <!-- Stickers Section -->
    <section id="stickers" class="stickers-section">
        <div class="container">
            <h2 class="section-title">Featured Stickers</h2>
            <div class="stickers-grid">
                <div class="sticker-card" onclick="addToCart('Cute Cat', 4.99, 'cat-sticker.jpg')">
                    <img src="https://images.unsplash.com/photo-1514888286974-6c03e2ca1dba?w=400&h=250&fit=crop" alt="Cute Cat" class="sticker-image">
                    <div class="sticker-info">
                        <div class="sticker-name">Cute Cat</div>
                        <div class="sticker-price">$4.99</div>
                        <button class="add-to-cart">Add to Cart</button>
                    </div>
                </div>

                <div class="sticker-card" onclick="addToCart('Space Rocket', 5.99, 'rocket-sticker.jpg')">
                    <img src="https://images.unsplash.com/photo-1462331940025-496dfbfc7564?w=400&h=250&fit=crop" alt="Space Rocket" class="sticker-image">
                    <div class="sticker-info">
                        <div class="sticker-name">Space Rocket</div>
                        <div class="sticker-price">$5.99</div>
                        <button class="add-to-cart">Add to Cart</button>
                    </div>
                </div>

                <div class="sticker-card" onclick="addToCart('Happy Sun', 3.99, 'sun-sticker.jpg')">
                    <img src="https://images.unsplash.com/photo-1517423440428-d5e550343c31?w=400&h=250&fit=crop" alt="Happy Sun" class="sticker-image">
                    <div class="sticker-info">
                        <div class="sticker-name">Happy Sun</div>
                        <div class="sticker-price">$3.99</div>
                        <button class="add-to-cart">Add to Cart</button>
                    </div>
                </div>

                <div class="sticker-card" onclick="addToCart('Cool Dino', 6.49, 'dino-sticker.jpg')">
                    <img src="https://images.unsplash.com/photo-1544968045-8ff1ce7a3bce?w=400&h=250&fit=crop" alt="Cool Dino" class="sticker-image">
                    <div class="sticker-info">
                        <div class="sticker-name">Cool Dino</div>
                        <div class="sticker-price">$6.49</div>
                        <button class="add-to-cart">Add to Cart</button>
                    </div>
                </div>

                <div class="sticker-card" onclick="addToCart('Pizza Party', 4.49, 'pizza-sticker.jpg')">
                    <img src="https://images.unsplash.com/photo-1513104890138-7c749659a591?w=400&h=250&fit=crop" alt="Pizza Party" class="sticker-image">
                    <div class="sticker-info">
                        <div class="sticker-name">Pizza Party</div>
                        <div class="sticker-price">$4.49</div>
                        <button class="add-to-cart">Add to Cart</button>
                    </div>
                </div>

                <div class="sticker-card" onclick="addToCart('Retro Game', 5.29, 'game-sticker.jpg')">
                    <img src="https://images.unsplash.com/photo-1618606610262-2f5c2c414af8?w=400&h=250&fit=crop" alt="Retro Game" class="sticker-image">
                    <div class="sticker-info">
                        <div class="sticker-name">Retro Game</div>
                        <div class="sticker-price">$5.29</div>
                        <button class="add-to-cart">Add to Cart</button>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Cart Modal -->
    <div id="cartModal" class="cart-modal">
        <div class="cart-content">
            <span class="close-cart" onclick="toggleCart()">&times;</span>
            <h2>🛒 Shopping Cart</h2>
            <div id="cartItems"></div>
            <div style="margin-top: 2rem; text-align: right;">
                <h3>Total: $<span id="cartTotal">0.00</span></h3>
                <button style="background: #28a745; color: white; padding: 1rem 2rem; border: none; border-radius: 10px; font-size: 1.1rem; cursor: pointer;" onclick="checkout()">Checkout</button>
            </div>
        </div>
    </div>

    <!-- Footer -->
    <footer>
        <div class="container">
            <h3>StickerHub</h3>
            <p>Your one-stop shop for amazing stickers!</p>
            <div class="social-links">
                <a href="#">📘</a>
                <a href="#">📷</a>
                <a href="#">🐦</a>
                <a href="#">💼</a>
            </div>
            <p>&copy; 2024 StickerHub. All rights reserved.</p>
        </div>
    </footer>

    <script>
        let cart = [];
        let cartCount = 0;

        function addToCart(name, price, image) {
            cart.push({ name, price, image });
            cartCount++;
            updateCartUI();
            alert(`${name} added to cart! 🎉`);
        }

        function updateCartUI() {
            document.querySelector('.cart-btn').textContent = `🛒 Cart (${cartCount})`;
        }

        function toggleCart() {
            const modal = document.getElementById('cartModal');
            modal.style.display = modal.style.display === 'block' ? 'none' : 'block';
            if (modal.style.display === 'block') {
                displayCartItems();
            }
        }

        function displayCartItems() {
            const cartItems = document.getElementById('cartItems');
            const cartTotal = document.getElementById('cartTotal');
            
            if (cart.length === 0) {
                cartItems.innerHTML = '<p>Your cart is empty 😢</p>';
                cartTotal.textContent = '0.00';
                return;
            }

            let total = 0;
            cartItems.innerHTML = cart.map((item, index) => {
                total += item.price;
                return `
                    <div style="display: flex; justify-content: space-between; align-items: center; padding: 1rem 0; border-bottom: 1px solid #eee;">
                        <div>
                            <h4>${item.name}</h4>
                            <span>$${item.price.toFixed(2)}</span>
                        </div>
                        <button onclick="removeFromCart(${index})" style="background: #dc3545; color: white; border: none; padding: 0.5rem 1rem; border-radius: 5px; cursor: pointer;">Remove</button>
                    </div>
                `;
            }).join('');
            
            cartTotal.textContent = total.toFixed(2);
        }

        function removeFromCart(index) {
            cart.splice(index, 1);
            cartCount--;
            updateCartUI();
            displayCartItems();
        }

        function checkout() {
            if (cart.length === 0) {
                alert('Your cart is empty!');
                return;
            }
            alert('Thank you for your purchase! 🚀');
            cart = [];
            cartCount = 0;
            updateCartUI();
            toggleCart();
        }

        // Close modal when clicking outside
        window.onclick = function(event) {
            const modal = document.getElementById('cartModal');
            if (event.target === modal) {
                toggleCart();
            }
        }

        // Smooth scrolling for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });
    </script>
</body>
</html>
