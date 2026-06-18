<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Professional Car Washing & Detailing</title>
    <style>
        /* Reset and Base Styles */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: #f4f9fc;
            color: #333;
            line-height: 1.6;
        }

        /* Navigation Bar */
        header {
            background-color: #ffffff;
            padding: 20px;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .nav-container {
            max-width: 1100px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 24px;
            font-weight: bold;
            color: #0066cc;
        }

        .logo span {
            color: #00bfff;
        }

        .nav-phone {
            font-weight: bold;
            color: #0066cc;
            text-decoration: none;
            border: 2px solid #0066cc;
            padding: 8px 15px;
            border-radius: 5px;
            transition: all 0.3s ease;
        }

        .nav-phone:hover {
            background-color: #0066cc;
            color: white;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, #0066cc 0%, #00bfff 100%);
            color: white;
            padding: 80px 20px;
            text-align: center;
        }

        .hero-container {
            max-width: 800px;
            margin: 0 auto;
        }

        .hero h1 {
            font-size: 42px;
            margin-bottom: 20px;
            font-weight: 800;
        }

        .hero p {
            font-size: 20px;
            margin-bottom: 30px;
            opacity: 0.9;
        }

        .cta-button {
            display: inline-block;
            background-color: #ffffff;
            color: #0066cc;
            font-size: 20px;
            font-weight: bold;
            padding: 15px 35px;
            border-radius: 5px;
            text-decoration: none;
            box-shadow: 0 4px 15px rgba(0,0,0,0.15);
            transition: transform 0.2s, box-shadow 0.2s;
        }

        .cta-button:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(0,0,0,0.2);
        }

        /* Services Section */
        .services {
            padding: 60px 20px;
            max-width: 1100px;
            margin: 0 auto;
        }

        .section-title {
            text-align: center;
            font-size: 32px;
            color: #0066cc;
            margin-bottom: 40px;
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
        }

        .service-card {
            background: white;
            padding: 30px;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
            text-align: center;
            border-top: 4px solid #00bfff;
        }

        .service-card h3 {
            font-size: 22px;
            margin-bottom: 15px;
            color: #0066cc;
        }

        .price {
            font-size: 28px;
            font-weight: bold;
            color: #333;
            margin: 15px 0;
        }

        /* Contact / Info Section */
        .contact-info {
            background-color: #ffffff;
            padding: 60px 20px;
            text-align: center;
            border-top: 1px solid #e1e8ed;
        }

        .contact-container {
            max-width: 600px;
            margin: 0 auto;
        }

        .contact-container h2 {
            color: #0066cc;
            margin-bottom: 15px;
        }

        .owner-name {
            font-size: 22px;
            font-weight: 600;
            margin-bottom: 5px;
        }

        .owner-email {
            font-size: 18px;
            color: #555;
            margin-bottom: 15px;
        }

        .owner-email a {
            color: #0066cc;
            text-decoration: none;
        }

        .phone-display {
            font-size: 36px;
            font-weight: bold;
            color: #0066cc;
            margin: 20px 0;
            display: block;
            text-decoration: none;
        }

        /* Footer */
        footer {
            background-color: #003366;
            color: white;
            text-align: center;
            padding: 20px;
            font-size: 14px;
        }

        /* Responsive Design */
        @media (max-width: 600px) {
            .hero h1 { font-size: 32px; }
            .hero p { font-size: 16px; }
            .phone-display { font-size: 28px; }
        }
    </style>
</head>
<body>

    <!-- Header / Nav -->
    <header>
        <div class="nav-container">
            <div class="logo">Coats <span>Car Wash</span></div>
            <a href="tel:8169519801" class="nav-phone">📞 Call Now</a>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <div class="hero-container">
            <h1>Show Your Car Some Love</h1>
            <p>Professional, reliable, and detailed car washing services right in your neighborhood. We make your ride shine like new!</p>
            <a href="tel:8169519801" class="cta-button">Book A Wash Now</a>
        </div>
    </section>

    <!-- Services Section -->
    <section class="services">
        <h2 class="section-title">Our Wash Packages</h2>
        <div class="services-grid">
            
            <div class="service-card">
                <h3>Standard Wash</h3>
                <p>Exterior hand wash, wheel cleaning, window wipe-down, and tire shine.</p>
                <div class="price">$20</div>
            </div>

            <div class="service-card">
                <h3>Deluxe Clean</h3>
                <p>Standard wash plus full interior vacuuming, dashboard wipe-down, and door jambs.</p>
                <div class="price">$30</div>
            </div>

            <div class="service-card">
                <h3>The Full Detail</h3>
                <p>Deluxe clean plus interior deep shampoo, hand wax, and odor eliminator.</p>
                <div class="price">$50</div>
            </div>

        </div>
    </section>

    <!-- Contact Info Section -->
    <section class="contact-info">
        <div class="contact-container">
            <h2>Ready to Schedule?</h2>
            <p>Call, text, or email to secure your spot today. Flexible hours to fit your schedule!</p>
            
            <div class="owner-name">Owner: Daequin Coats</div>
            <div class="owner-email">Email: <a href="mailto:daequincoats@gmail.com">daequincoats@gmail.com</a></div>
            
            <a href="tel:8169519801" class="phone-display">816-951-9801</a>
            
            <p>📍 Serving Saint Joseph and surrounding areas</p>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <p>&copy; 2026 Coats Car Wash Business. All Rights Reserved.</p>
    </footer>

</body>
</html>
