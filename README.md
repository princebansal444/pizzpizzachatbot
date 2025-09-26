# pizzpizzachatbot


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pizz Pizza</title>
    <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&family=Playfair+Display:wght@700&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary-color: #d9534f; /* A reddish color, like tomato sauce */
            --secondary-color: #f0ad4e; /* A yellowish color, like melted cheese */
            --dark-color: #2c3e50; /* A dark color for text and accents */
            --light-color: #f4f4f4; /* A light color for the background */
            --font-family-header: 'Playfair Display', serif;
            --font-family-body: 'Roboto', sans-serif;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: var(--font-family-body);
            background-color: var(--light-color);
            color: var(--dark-color);
            line-height: 1.6;
        }

        .container {
            max-width: 1100px;
            margin: auto;
            overflow: hidden;
            padding: 0 20px;
        }

        /* Header */
        header {
            background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)), url('https://images.unsplash.com/photo-1574126154517-d1e0d89ef015') no-repeat center center/cover;
            color: white;
            padding: 60px 0;
            text-align: center;
            border-bottom: 5px solid var(--primary-color);
            animation: fadeIn 2s ease-in-out;
        }

        header h1 {
            font-family: var(--font-family-header);
            font-size: 4rem;
            margin-bottom: 10px;
            letter-spacing: 2px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
        }

        header p {
            font-size: 1.2rem;
            margin-bottom: 20px;
        }

        .cta-button {
            display: inline-block;
            background: var(--primary-color);
            color: white;
            padding: 12px 25px;
            text-decoration: none;
            border-radius: 50px;
            font-size: 1.1rem;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .cta-button:hover {
            transform: scale(1.05);
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }

        /* Main Content */
        .pizza-menu {
            padding: 40px 0;
            text-align: center;
        }

        .pizza-menu h2 {
            font-family: var(--font-family-header);
            font-size: 2.5rem;
            margin-bottom: 30px;
            color: var(--primary-color);
        }

        .menu-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
        }

        .pizza-card {
            background: white;
            border-radius: 10px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
            overflow: hidden;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .pizza-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 8px 16px rgba(0,0,0,0.2);
        }

        .pizza-card img {
            width: 100%;
            height: 200px;
            object-fit: cover;
        }

        .card-content {
            padding: 20px;
        }

        .card-content h3 {
            font-family: var(--font-family-header);
            font-size: 1.5rem;
            margin-bottom: 10px;
        }

        .card-content p {
            font-size: 0.9rem;
            margin-bottom: 15px;
            color: #666;
        }

        .price {
            font-size: 1.3rem;
            font-weight: bold;
            color: var(--primary-color);
        }

        .add-to-cart-btn {
            background: var(--secondary-color);
            color: var(--dark-color);
            border: none;
            padding: 10px 20px;
            border-radius: 25px;
            cursor: pointer;
            transition: background 0.3s ease, transform 0.3s ease;
        }

        .add-to-cart-btn:hover {
            background: #e69c3a;
            transform: scale(1.05);
        }

        /* Order Section */
        .order-section {
            background: var(--primary-color);
            color: white;
            padding: 50px 0;
            text-align: center;
        }

        .order-section h2 {
            font-family: var(--font-family-header);
            font-size: 2.5rem;
            margin-bottom: 20px;
        }

        .order-form {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 15px;
            max-width: 500px;
            margin: auto;
        }

        .order-form input, .order-form textarea {
            width: 100%;
            padding: 12px;
            border-radius: 5px;
            border: none;
            font-size: 1rem;
        }

        .order-form textarea {
            resize: vertical;
        }

        .order-form button {
            background: var(--dark-color);
            color: white;
            padding: 12px 30px;
            border: none;
            border-radius: 50px;
            font-size: 1.1rem;
            cursor: pointer;
            transition: background 0.3s ease;
        }

        .order-form button:hover {
            background: #34495e;
        }

        /* Footer */
        footer {
            background: var(--dark-color);
            color: white;
            text-align: center;
            padding: 20px 0;
        }

        /* Animations */
        @keyframes fadeIn {
            from {
                opacity: 0;
            }
            to {
                opacity: 1;
            }
        }
    </style>
</head>
<body>

    <header>
        <div class="container">
            <h1>Pizz Pizza 🍕</h1>
            <p>Your one-stop shop for deliciously cheesy, perfectly baked pizza. Every slice is a masterpiece!</p>
            <a href="#menu" class="cta-button">Explore Our Menu</a>
        </div>
    </header>

    <main>
        <section id="menu" class="pizza-menu">
            <div class="container">
                <h2>Our Delicious Pizzas</h2>
                <div class="menu-grid">
                    <div class="pizza-card">
                        <img src="https://images.unsplash.com/photo-1594007654729-407edc192078" alt="Classic Margherita Pizza">
                        <div class="card-content">
                            <h3>Classic Margherita</h3>
                            <p>Simple, yet perfect. Tomato sauce, fresh mozzarella, and basil.</p>
                            <span class="price">$15.99</span>
                            <button class="add-to-cart-btn" data-pizza="Margherita">Add to Cart</button>
                        </div>
                    </div>

                    <div class="pizza-card">
                        <img src="https://images.unsplash.com/photo-1627685970222-3c8004f2f451" alt="Pepperoni Feast Pizza">
                        <div class="card-content">
                            <h3>Pepperoni Feast</h3>
                            <p>Generous layers of spicy pepperoni and extra cheese.</p>
                            <span class="price">$18.50</span>
                            <button class="add-to-cart-btn" data-pizza="Pepperoni Feast">Add to Cart</button>
                        </div>
                    </div>

                    <div class="pizza-card">
                        <img src="https://images.unsplash.com/photo-1593560708920-61dd98c46c03" alt="Veggie Supreme Pizza">
                        <div class="card-content">
                            <h3>Veggie Supreme</h3>
                            <p>Loaded with bell peppers, onions, olives, and mushrooms.</p>
                            <span class="price">$16.99</span>
                            <button class="add-to-cart-btn" data-pizza="Veggie Supreme">Add to Cart</button>
                        </div>
                    </div>

                    </div>
            </div>
        </section>

        <section id="order" class="order-section">
            <div class="container">
                <h2>Place Your Order</h2>
                <p>Ready to get your pizza? Fill out the form below!</p>
                <form class="order-form">
                    <input type="text" placeholder="Your Name" required>
                    <input type="email" placeholder="Your Email" required>
                    <input type="text" placeholder="Delivery Address" required>
                    <textarea rows="4" placeholder="Special Instructions (e.g., 'no onions')" required></textarea>
                    <button type="submit">Order Now!</button>
                </form>
            </div>
        </section>
    </main>

    <footer>
        <div class="container">
            <p>&copy; 2025 Pizz Pizza. All rights reserved.</p>
        </div>
    </footer>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const addToCartButtons = document.querySelectorAll('.add-to-cart-btn');

            addToCartButtons.forEach(button => {
                button.addEventListener('click', () => {
                    const pizzaName = button.getAttribute('data-pizza');
                    alert(`${pizzaName} has been added to your cart! (Just kidding, this is a demo!)`);
                });
            });

            // Optional: Smooth scroll for the CTA button
            document.querySelector('a[href="#menu"]').addEventListener('click', function(e) {
                e.preventDefault();
                const targetId = this.getAttribute('href');
                const targetElement = document.querySelector(targetId);
                window.scrollTo({
                    top: targetElement.offsetTop - 20, // Adjust for some padding
                    behavior: 'smooth'
                });
            });
        });
    </script>
    <script>
  window.watsonAssistantChatOptions = {
    integrationID: "1fa86569-aa65-4f6e-be75-567a32ed0654", // The ID of this integration.
    region: "us-south", // The region your integration is hosted in.
    serviceInstanceID: "a4900ae6-06a6-4917-9746-b453ed260c98", // The ID of your service instance.
    onLoad: async (instance) => { await instance.render(); }
  };
  setTimeout(function(){
    const t=document.createElement('script');
    t.src="https://web-chat.global.assistant.watson.appdomain.cloud/versions/" + (window.watsonAssistantChatOptions.clientVersion || 'latest') + "/WatsonAssistantChatEntry.js";
    document.head.appendChild(t);
  });
</script>
</body>
</html>
