<!DOCTYPE html>
<html lang="en">
<head>
    <metscharset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Shaka Does It All | Race-Track Mechanic Services</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&family=Racing+Sans+One&family=Dancing+Script:wght@700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --racing-red: #D40000;
            --dark-bg: #242424;
            --white-base: #FFFFFF;
            --grey-text: #CFCFCF;
            --card-grey: rgba(36, 36, 36, 0.85);
            --light-grey: #F5F5F5;
            --accent-black: #000000;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Orbitron', sans-serif;
            background-color: var(--white-base);
            color: var(--dark-bg);
            line-height: 1.6;
            overflow-x: hidden;
            background-image: 
                radial-gradient(circle at 10% 20%, rgba(212, 0, 0, 0.03) 0%, transparent 20%),
                radial-gradient(circle at 90% 80%, rgba(36, 36, 36, 0.03) 0%, transparent 20%);
        }
        
        /* Header & Navigation */
        header {
            background-color: var(--white-base);
            padding: 20px 0;
            border-bottom: 3px solid var(--racing-red);
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }
        
        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 15px;
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            font-family: 'Racing Sans One', cursive;
            font-size: 2.2rem;
            color: var(--racing-red);
            text-transform: uppercase;
            letter-spacing: 1.5px;
            text-shadow: 1px 1px 3px rgba(0, 0, 0, 0.2);
            position: relative;
        }
        
        .logo::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 100%;
            height: 2px;
            background: var(--racing-red);
            box-shadow: 0 0 10px var(--racing-red);
        }
        
        nav ul {
            display: flex;
            list-style: none;
        }
        
        nav li {
            margin-left: 30px;
        }
        
        nav a {
            font-family: 'Racing Sans One', cursive;
            font-size: 1.2rem;
            color: var(--dark-bg);
            text-decoration: none;
            text-transform: uppercase;
            letter-spacing: 1px;
            position: relative;
            padding: 5px 0;
            transition: color 0.3s ease;
        }
        
        nav a:hover {
            color: var(--racing-red);
        }
        
        .nav-underline {
            position: absolute;
            bottom: 0;
            left: 0;
            width: 0;
            height: 3px;
            background-color: var(--racing-red);
            transition: width 0.3s ease;
            box-shadow: 0 0 8px var(--racing-red);
        }
        
        nav a:hover .nav-underline {
            width: 100%;
        }
        
        .mobile-menu-btn {
            display: none;
            background: none;
            border: none;
            font-size: 1.5rem;
            color: var(--racing-red);
            cursor: pointer;
        }
        
        /* Section Styles */
        section {
            padding: 80px 0;
        }
        
        .section-title {
            font-family: 'Racing Sans One', cursive;
            font-size: 2.8rem;
            color: var(--racing-red);
            text-align: center;
            margin-bottom: 50px;
            text-transform: uppercase;
            letter-spacing: 2px;
            position: relative;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.1);
        }
        
        .section-title::before, .section-title::after {
            content: '';
            position: absolute;
            top: 50%;
            width: 30%;
            height: 3px;
            background-color: var(--racing-red);
            transform: translateY(-50%);
        }
        
        .section-title::before {
            left: 0;
            background-image: 
                linear-gradient(90deg, transparent, var(--racing-red)),
                repeating-linear-gradient(90deg, var(--white-base), var(--white-base) 10px, transparent 10px, transparent 20px);
        }
        
        .section-title::after {
            right: 0;
            background-image: 
                linear-gradient(90deg, var(--racing-red), transparent),
                repeating-linear-gradient(90deg, var(--white-base), var(--white-base) 10px, transparent 10px, transparent 20px);
        }
        
        /* About Section */
        .about-content {
            background-color: var(--card-grey);
            border: 2px solid var(--racing-red);
            border-radius: 5px;
            padding: 40px;
            color: var(--grey-text);
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
            max-width: 900px;
            margin: 0 auto;
            position: relative;
            overflow: hidden;
        }
        
        .about-content::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(212, 0, 0, 0.1) 0%, transparent 70%);
            z-index: -1;
        }
        
        .about-text {
            font-size: 1.2rem;
            line-height: 1.8;
            text-align: center;
        }
        
        .about-text strong {
            color: var(--racing-red);
            font-weight: 900;
        }
        
        /* Services Section */
        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 30px;
            margin-top: 40px;
        }
        
        .service-card {
            background-color: var(--card-grey);
            border: 2px solid var(--racing-red);
            border-radius: 5px;
            overflow: hidden;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            color: var(--grey-text);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }
        
        .service-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.3), 0 0 20px rgba(212, 0, 0, 0.2);
        }
        
        .service-image {
            height: 200px;
            width: 100%;
            object-fit: cover;
            border-bottom: 2px solid var(--racing-red);
        }
        
        .service-content {
            padding: 25px;
        }
        
        .service-title {
            font-family: 'Racing Sans One', cursive;
            font-size: 1.8rem;
            color: var(--racing-red);
            margin-bottom: 15px;
            text-transform: uppercase;
            letter-spacing: 1px;
        }
        
        .service-price {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--white-base);
            margin: 10px 0;
            background-color: rgba(212, 0, 0, 0.2);
            display: inline-block;
            padding: 5px 15px;
            border-radius: 3px;
        }
        
        .service-list {
            list-style-type: none;
            margin-top: 15px;
        }
        
        .service-list li {
            padding: 5px 0;
            border-bottom: 1px solid rgba(207, 207, 207, 0.2);
            position: relative;
            padding-left: 25px;
        }
        
        .service-list li:before {
            content: '✓';
            position: absolute;
            left: 0;
            color: var(--racing-red);
            font-weight: bold;
        }
        
        /* Skills Breakdown */
        .skills-container {
            background-color: var(--card-grey);
            border: 2px solid var(--racing-red);
            border-radius: 5px;
            padding: 40px;
            color: var(--grey-text);
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
            margin-top: 30px;
        }
        
        .skill-category {
            margin-bottom: 30px;
        }
        
        .skill-category:last-child {
            margin-bottom: 0;
        }
        
        .skill-title {
            font-family: 'Racing Sans One', cursive;
            font-size: 1.5rem;
            color: var(--racing-red);
            margin-bottom: 15px;
            text-transform: uppercase;
            letter-spacing: 1px;
            border-bottom: 2px solid var(--racing-red);
            padding-bottom: 5px;
            display: inline-block;
        }
        
        .skill-items {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 15px;
        }
        
        .skill-item {
            background-color: rgba(0, 0, 0, 0.3);
            padding: 12px 15px;
            border-radius: 3px;
            border-left: 3px solid var(--racing-red);
        }
        
        /* Gallery Section */
        .gallery-container {
            position: relative;
            max-width: 1200px;
            margin: 0 auto;
            overflow: hidden;
            border: 3px solid var(--racing-red);
            border-radius: 5px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
        }
        
        .gallery-slider {
            display: flex;
            transition: transform 0.5s ease;
        }
        
        .gallery-slide {
            min-width: 100%;
            height: 500px;
        }
        
        .gallery-slide img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        
        .gallery-nav {
            position: absolute;
            top: 50%;
            transform: translateY(-50%);
            background-color: rgba(36, 36, 36, 0.8);
            color: var(--white-base);
            border: 2px solid var(--racing-red);
            width: 50px;
            height: 50px;
            border-radius: 50%;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 1.5rem;
            cursor: pointer;
            transition: all 0.3s ease;
            z-index: 10;
        }
        
        .gallery-nav:hover {
            background-color: var(--racing-red);
            box-shadow: 0 0 15px var(--racing-red);
        }
        
        .gallery-prev {
            left: 20px;
        }
        
        .gallery-next {
            right: 20px;
        }
        
        .gallery-dots {
            display: flex;
            justify-content: center;
            margin-top: 20px;
        }
        
        .gallery-dot {
            width: 12px;
            height: 12px;
            background-color: var(--grey-text);
            border-radius: 50%;
            margin: 0 8px;
            cursor: pointer;
            transition: background-color 0.3s ease;
        }
        
        .gallery-dot.active {
            background-color: var(--racing-red);
            box-shadow: 0 0 8px var(--racing-red);
        }
        
        /* Booking Section */
        .booking-form {
            background-color: var(--card-grey);
            border: 2px solid var(--racing-red);
            border-radius: 5px;
            padding: 40px;
            max-width: 800px;
            margin: 0 auto;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
        }
        
        .form-group {
            margin-bottom: 25px;
        }
        
        .form-group label {
            display: block;
            font-family: 'Orbitron', sans-serif;
            font-weight: 700;
            color: var(--grey-text);
            margin-bottom: 8px;
            text-transform: uppercase;
            letter-spacing: 1px;
        }
        
        .form-control {
            width: 100%;
            padding: 12px 15px;
            background-color: rgba(0, 0, 0, 0.4);
            border: 1px solid rgba(207, 207, 207, 0.3);
            border-radius: 3px;
            color: var(--white-base);
            font-family: 'Orbitron', sans-serif;
            font-size: 1rem;
            transition: border 0.3s ease, box-shadow 0.3s ease;
        }
        
        .form-control:focus {
            outline: none;
            border-color: var(--racing-red);
            box-shadow: 0 0 10px rgba(212, 0, 0, 0.5);
        }
        
        .form-row {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }
        
        .submit-btn {
            display: block;
            width: 100%;
            padding: 15px;
            background-color: var(--racing-red);
            color: var(--white-base);
            border: none;
            border-radius: 3px;
            font-family: 'Racing Sans One', cursive;
            font-size: 1.3rem;
            text-transform: uppercase;
            letter-spacing: 2px;
            cursor: pointer;
            transition: all 0.3s ease;
            margin-top: 20px;
            position: relative;
            overflow: hidden;
        }
        
        .submit-btn:hover {
            background-color: #b30000;
            box-shadow: 0 10px 20px rgba(212, 0, 0, 0.3);
            letter-spacing: 3px;
        }
        
        .submit-btn:active {
            transform: scale(0.98);
        }
        
        .engine-vibration {
            animation: vibrate 0.1s infinite;
        }
        
        @keyframes vibrate {
            0% { transform: translateX(0); }
            25% { transform: translateX(-1px); }
            50% { transform: translateX(1px); }
            75% { transform: translateX(-1px); }
            100% { transform: translateX(0); }
        }
        
        /* Success/Error Messages */
        .form-message {
            padding: 15px;
            margin: 20px 0;
            border-radius: 5px;
            text-align: center;
            font-weight: bold;
            display: none;
        }
        
        .form-message.success {
            background-color: rgba(0, 128, 0, 0.2);
            color: #4CAF50;
            border: 2px solid #4CAF50;
        }
        
        .form-message.error {
            background-color: rgba(212, 0, 0, 0.2);
            color: var(--racing-red);
            border: 2px solid var(--racing-red);
        }
        
        /* Footer */
        footer {
            background-color: var(--dark-bg);
            color: var(--grey-text);
            padding: 40px 0 20px;
            border-top: 3px solid var(--racing-red);
        }
        
        .footer-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            margin-bottom: 30px;
        }
        
        .footer-logo {
            font-family: 'Racing Sans One', cursive;
            font-size: 1.8rem;
            color: var(--racing-red);
            text-transform: uppercase;
            letter-spacing: 1.5px;
        }
        
        .contact-info {
            text-align: right;
        }
        
        .contact-info p {
            margin-bottom: 10px;
            display: flex;
            align-items: center;
            justify-content: flex-end;
        }
        
        .contact-info i {
            color: var(--racing-red);
            margin-right: 10px;
            font-size: 1.2rem;
        }
        
        .copyright {
            text-align: center;
            padding-top: 20px;
            border-top: 1px solid rgba(207, 207, 207, 0.2);
            font-size: 0.9rem;
            color: #999;
        }
        
        /* Red Racing Stripes */
        .racing-stripe {
            height: 5px;
            background: repeating-linear-gradient(90deg, var(--racing-red), var(--racing-red) 20px, var(--white-base) 20px, var(--white-base) 40px);
            margin: 30px 0;
        }
        
        /* Responsive Design */
        @media (max-width: 992px) {
            .services-grid {
                grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            }
            
            .form-row {
                grid-template-columns: 1fr;
            }
        }
        
        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
            }
            
            .logo {
                margin-bottom: 20px;
                font-size: 1.8rem;
            }
            
            nav ul {
                flex-wrap: wrap;
                justify-content: center;
            }
            
            nav li {
                margin: 0 10px 10px;
            }
            
            .section-title {
                font-size: 2.2rem;
            }
            
            .about-content, .skills-container, .booking-form {
                padding: 25px;
            }
            
            .gallery-slide {
                height: 400px;
            }
            
            .footer-content {
                flex-direction: column;
                text-align: center;
            }
            
            .contact-info {
                text-align: center;
                margin-top: 20px;
            }
            
            .contact-info p {
                justify-content: center;
            }
        }
        
        @media (max-width: 576px) {
            .mobile-menu-btn {
                display: block;
                position: absolute;
                top: 25px;
                right: 20px;
            }
            
            nav {
                display: none;
                width: 100%;
                margin-top: 20px;
            }
            
            nav.active {
                display: block;
            }
            
            nav ul {
                flex-direction: column;
            }
            
            nav li {
                margin: 0 0 15px 0;
                width: 100%;
                text-align: center;
            }
            
            .header-content {
                align-items: flex-start;
            }
            
            .section-title {
                font-size: 1.8rem;
            }
            
            .section-title::before, .section-title::after {
                width: 20%;
            }
            
            .gallery-slide {
                height: 300px;
            }
            
            .gallery-nav {
                width: 40px;
                height: 40px;
                font-size: 1.2rem;
            }
        }
        
        /* Checkered Flag Pattern */
        .checkered-bg {
            background-image: 
                linear-gradient(45deg, var(--dark-bg) 25%, transparent 25%),
                linear-gradient(-45deg, var(--dark-bg) 25%, transparent 25%),
                linear-gradient(45deg, transparent 75%, var(--dark-bg) 75%),
                linear-gradient(-45deg, transparent 75%, var(--dark-bg) 75%);
            background-size: 20px 20px;
            background-position: 0 0, 0 10px, 10px -10px, -10px 0px;
            opacity: 0.05;
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -1;
        }
        
        /* Metallic Shine Effect */
        .metallic-text {
            background: linear-gradient(to bottom, #ff3333, #990000, #ff3333);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.5);
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo metallic-text">SHAKA DOES IT ALL</div>
                <button class="mobile-menu-btn" id="mobileMenuBtn">
                    <i class="fas fa-bars"></i>
                </button>
                <nav id="mainNav">
                    <ul>
                        <li><a href="#about">About <span class="nav-underline"></span></a></li>
                        <li><a href="#services">Services <span class="nav-underline"></span></a></li>
                        <li><a href="#skills">Options <span class="nav-underline"></span></a></li>
                        <li><a href="#gallery">Gallery <span class="nav-underline"></span></a></li>
                        <li><a href="#booking">Booking <span class="nav-underline"></span></a></li>
                    </ul>
                </nav>
            </div>
        </div>
    </header>

    <!-- Racing Stripe -->
    <div class="racing-stripe"></div>

    <!-- About Section -->
    <section id="about">
        <div class="container">
            <h2 class="section-title">About Shaka</h2>
            <div class="about-content">
                <div class="checkered-bg"></div>
                <p class="about-text">
                    Shaka is your go-to guy for <strong>speed, care, precision, and real hustle</strong>. With years of hands-on experience in auto detailing, painting, pressure washing, landscaping, and handyman tasks, he approaches every job with the dedication of a race-day mechanic. No luxury fluff, no neon gimmicks—just <strong>quality work done fast and right</strong>. When Shaka says he does it all, he means it.
                </p>
            </div>
        </div>
    </section>

    <!-- Services Section -->
    <section id="services">
        <div class="container">
            <h2 class="section-title">Main Services</h2>
            <div class="services-grid">
                <!-- Car Detailing -->
                <div class="service-card">
                    <img src="https://i.postimg.cc/8PSGJcKB/IMG_7058.jpg" alt="Car Detailing" class="service-image">
                    <div class="service-content">
                        <h3 class="service-title">Car Detailing</h3>
                        <div class="service-price">Cars $50 / SUVs $60 / Trucks $70</div>
                        <ul class="service-list">
                            <li>Inside + outside</li>
                            <li>Vacuum</li>
                            <li>Dashboard wipe</li>
                            <li>Windows</li>
                            <li>Tire shine</li>
                            <li>Deep shampoo (sold separately)</li>
                        </ul>
                    </div>
                </div>
                
                <!-- Car Painting -->
                <div class="service-card">
                    <img src="https://i.postimg.cc/TY6xL17g/IMG_7060.jpg" alt="Car Painting" class="service-image">
                    <div class="service-content">
                        <h3 class="service-title">Car Painting</h3>
                        <p>Professional painting services for any vehicle.</p>
                        <ul class="service-list">
                            <li>Touch-ups</li>
                            <li>Scratch repair</li>
                            <li>Panel repaint</li>
                            <li>Full color refresh</li>
                        </ul>
                    </div>
                </div>
                
                <!-- Pressure Washing -->
                <div class="service-card">
                    <img src="https://i.postimg.cc/hPBnzvyz/IMG_7061.jpg" alt="Pressure Washing" class="service-image">
                    <div class="service-content">
                        <h3 class="service-title">Pressure Washing</h3>
                        <p>High-pressure cleaning for all surfaces.</p>
                        <ul class="service-list">
                            <li>Driveways</li>
                            <li>Walkways</li>
                            <li>Porches</li>
                            <li>Siding</li>
                            <li>Deep cleaning</li>
                        </ul>
                    </div>
                </div>
                
                <!-- Landscaping -->
                <div class="service-card">
                    <img src="https://i.postimg.cc/PrjHpJ3w/IMG_7063.jpg" alt="Landscaping" class="service-image">
                    <div class="service-content">
                        <h3 class="service-title">Landscaping</h3>
                        <p>Keep your property looking sharp and clean.</p>
                        <ul class="service-list">
                            <li>Grass cutting</li>
                            <li>Leaf removal</li>
                            <li>Trimming</li>
                            <li>Debris cleanup</li>
                        </ul>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Skills Breakdown Section -->
    <section id="skills">
        <div class="container">
            <h2 class="section-title">Skill Breakdown</h2>
            <div class="skills-container">
                <div class="checkered-bg"></div>
                
                <div class="skill-category">
                    <h3 class="skill-title">Car Detailing Skills</h3>
                    <div class="skill-items">
                        <div class="skill-item">Interior Vacuuming (Floor, Seats, Trunk)</div>
                        <div class="skill-item">Dashboard & Console Cleaning</div>
                        <div class="skill-item">Window & Mirror Polish</div>
                        <div class="skill-item">Tire & Wheel Shine</div>
                        <div class="skill-item">Exterior Wash & Dry</div>
                        <div class="skill-item">Upholstery Shampoo (Add-on)</div>
                        <div class="skill-item">Headlight Restoration</div>
                        <div class="skill-item">Odor Elimination</div>
                    </div>
                </div>
                
                <div class="skill-category">
                    <h3 class="skill-title">Additional Services</h3>
                    <div class="skill-items">
                        <div class="skill-item">Handyman Tasks</div>
                        <div class="skill-item">Garage Clean-outs</div>
                        <div class="skill-item">Property Maintenance</div>
                        <div class="skill-item">Small Repairs</div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Gallery Section -->
    <section id="gallery">
        <div class="container">
            <h2 class="section-title">Work Gallery</h2>
            <div class="gallery-container">
                <div class="gallery-slider" id="gallerySlider">
                    <div class="gallery-slide">
                        <img src="https://i.postimg.cc/FsV4jv8y/IMG_7052.jpg" alt="Shaka's Work 1">
                    </div>
                    <div class="gallery-slide">
                        <img src="https://i.postimg.cc/tCNjhbwh/IMG_7051.jpg" alt="Shaka's Work 2">
                    </div>
                    <div class="gallery-slide">
                        <img src="https://i.postimg.cc/ncGJvxgD/IMG_7053.jpg" alt="Shaka's Work 3">
                    </div>
                    <div class="gallery-slide">
                        <img src="https://i.postimg.cc/m2ysQ4J1/IMG_7056.jpg" alt="Shaka's Work 4">
                    </div>
                    <div class="gallery-slide">
                        <img src="https://i.postimg.cc/QxJ3pDw9/IMG_7057.jpg" alt="Shaka's Work 5">
                    </div>
                </div>
                <div class="gallery-nav gallery-prev" id="prevSlide">
                    <i class="fas fa-chevron-left"></i>
                </div>
                <div class="gallery-nav gallery-next" id="nextSlide">
                    <i class="fas fa-chevron-right"></i>
                </div>
                <div class="gallery-dots" id="galleryDots">
                    <!-- Dots will be generated by JavaScript -->
                </div>
            </div>
        </div>
    </section>

    <!-- Booking Section -->
    <section id="booking">
        <div class="container">
            <h2 class="section-title">Book Your Service</h2>
            <div class="booking-form">
                <div class="checkered-bg"></div>
                
                <!-- Success/Error Messages -->
                <div id="formMessage" class="form-message"></div>
                
                <!-- FORM SUBMIT.CO FORM - WILL SEND TO codegenius90@gmail.com -->
                <form id="bookingForm" action="https://formsubmit.co/codegenius90@gmail.com" method="POST">
                    <!-- FormSubmit Configuration -->
                    <input type="hidden" name="_subject" value="NEW BOOKING - Shaka Does It All">
                    <input type="hidden" name="_template" value="table">
                    <input type="hidden" name="_captcha" value="false">
                    <input type="hidden" name="_next" value="#booking">
                    <input type="hidden" name="_autoresponse" value="Thanks for booking with Shaka Does It All! We've received your request and will contact you within 24 hours to confirm details. For immediate assistance, call (555) 123-4567.">
                    
                    <div class="form-group">
                        <label for="name">Full Name *</label>
                        <input type="text" id="name" name="name" class="form-control" required>
                    </div>
                    
                    <div class="form-group">
                        <label for="phone">Phone Number *</label>
                        <input type="tel" id="phone" name="phone" class="form-control" required>
                    </div>
                    
                    <div class="form-group">
                        <label for="address">Service Address *</label>
                        <input type="text" id="address" name="address" class="form-control" required>
                    </div>
                    
                    <div class="form-group">
                        <label for="service">Service Needed *</label>
                        <select id="service" name="service" class="form-control" required>
                            <option value="">Select a service</option>
                            <option value="Car Detailing">Car Detailing</option>
                            <option value="Car Painting">Car Painting</option>
                            <option value="Pressure Washing">Pressure Washing</option>
                            <option value="Landscaping">Landscaping</option>
                            <option value="Handyman Tasks">Handyman Tasks</option>
                            <option value="Clean-out">Clean-out</option>
                            <option value="Multiple Services">Multiple Services</option>
                        </select>
                    </div>
                    
                    <div class="form-row">
                        <div class="form-group">
                            <label for="date">Preferred Date *</label>
                            <input type="date" id="date" name="date" class="form-control" required>
                        </div>
                        
                        <div class="form-group">
                            <label for="time">Preferred Time *</label>
                            <select id="time" name="time" class="form-control" required>
                                <option value="">Select a time</option>
                                <option value="Morning (8am-12pm)">Morning (8am-12pm)</option>
                                <option value="Afternoon (12pm-4pm)">Afternoon (12pm-4pm)</option>
                                <option value="Evening (4pm-7pm)">Evening (4pm-7pm)</option>
                            </select>
                        </div>
                    </div>
                    
                    <div class="form-group">
                        <label for="notes">Additional Notes</label>
                        <textarea id="notes" name="notes" class="form-control" rows="4" placeholder="Any specific details about the job (vehicle type, property size, specific issues...)" name="notes"></textarea>
                    </div>
                    
                    <!-- Hidden fields for better organization in email -->
                    <input type="hidden" name="form_source" value="Shaka Does It All Website">
                    <input type="hidden" name="form_submission_date" value="" id="submissionDate">
                    
                    <button type="submit" class="submit-btn" id="submitBtn">
                        <span id="btnText">BOOK NOW</span>
                        <span id="btnLoading" style="display: none;">
                            <i class="fas fa-spinner fa-spin"></i> SENDING...
                        </span>
                    </button>
                    
                    <p style="text-align: center; margin-top: 15px; color: var(--grey-text); font-size: 0.9rem;">
                        <i class="fas fa-phone-alt" style="color: var(--racing-red); margin-right: 5px;"></i>
                        Prefer to call? <strong>(555) 123-4567</strong>
                    </p>
                </form>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-logo">SHAKA DOES IT ALL</div>
                <div class="contact-info">
                    <p><i class="fas fa-phone-alt"></i> Call: (555) 123-4567</p>
                    <p><i class="fas fa-envelope"></i> Email: contact@shakadoesitall.com</p>
                    <p><i class="fas fa-map-marker-alt"></i> Serving the entire metro area</p>
                </div>
            </div>
            <div class="copyright">
                &copy; 2023 Shaka Does It All. All rights reserved. | Race-track mechanic aesthetic
            </div>
        </div>
    </footer>

    <script>
        // Mobile menu toggle
        const mobileMenuBtn = document.getElementById('mobileMenuBtn');
        const mainNav = document.getElementById('mainNav');
        
        mobileMenuBtn.addEventListener('click', () => {
            mainNav.classList.toggle('active');
            mobileMenuBtn.innerHTML = mainNav.classList.contains('active') 
                ? '<i class="fas fa-times"></i>' 
                : '<i class="fas fa-bars"></i>';
        });
        
        // Gallery slider functionality
        const gallerySlider = document.getElementById('gallerySlider');
        const prevSlide = document.getElementById('prevSlide');
        const nextSlide = document.getElementById('nextSlide');
        const galleryDots = document.getElementById('galleryDots');
        
        let currentSlide = 0;
        const totalSlides = 5;
        
        // Create dots for gallery
        for (let i = 0; i < totalSlides; i++) {
            const dot = document.createElement('div');
            dot.classList.add('gallery-dot');
            if (i === 0) dot.classList.add('active');
            dot.dataset.index = i;
            dot.addEventListener('click', () => goToSlide(i));
            galleryDots.appendChild(dot);
        }
        
        function goToSlide(slideIndex) {
            currentSlide = slideIndex;
            gallerySlider.style.transform = `translateX(-${currentSlide * 100}%)`;
            
            // Update active dot
            document.querySelectorAll('.gallery-dot').forEach((dot, index) => {
                if (index === currentSlide) {
                    dot.classList.add('active');
                } else {
                    dot.classList.remove('active');
                }
            });
        }
        
        prevSlide.addEventListener('click', () => {
            currentSlide = currentSlide > 0 ? currentSlide - 1 : totalSlides - 1;
            goToSlide(currentSlide);
        });
        
        nextSlide.addEventListener('click', () => {
            currentSlide = currentSlide < totalSlides - 1 ? currentSlide + 1 : 0;
            goToSlide(currentSlide);
        });
        
        // Auto slide gallery every 5 seconds
        setInterval(() => {
            currentSlide = currentSlide < totalSlides - 1 ? currentSlide + 1 : 0;
            goToSlide(currentSlide);
        }, 5000);
        
        // Booking form handling
        const bookingForm = document.getElementById('bookingForm');
        const submitBtn = document.getElementById('submitBtn');
        const btnText = document.getElementById('btnText');
        const btnLoading = document.getElementById('btnLoading');
        const formMessage = document.getElementById('formMessage');
        const submissionDateField = document.getElementById('submissionDate');
        
        // Set submission date
        submissionDateField.value = new Date().toLocaleString();
        
        // Set min date for booking form to today
        const today = new Date().toISOString().split('T')[0];
        document.getElementById('date').min = today;
        
        // Add engine vibration effect on button hover
        submitBtn.addEventListener('mouseenter', () => {
            submitBtn.classList.add('engine-vibration');
            setTimeout(() => {
                submitBtn.classList.remove('engine-vibration');
            }, 300);
        });
        
        // Form submission handler
        bookingForm.addEventListener('submit', function(e) {
            // Show loading state
            btnText.style.display = 'none';
            btnLoading.style.display = 'inline';
            submitBtn.disabled = true;
            
            // Update submission date
            submissionDateField.value = new Date().toLocaleString();
            
            // Show sending message
            formMessage.textContent = "Sending your booking request...";
            formMessage.className = "form-message";
            formMessage.style.display = "block";
            
            // Add vibration effect
            submitBtn.classList.add('engine-vibration');
            
            // FormSubmit will handle the actual submission
            // The form will submit normally to FormSubmit.co
            
            // Remove vibration after 2 seconds
            setTimeout(() => {
                submitBtn.classList.remove('engine-vibration');
            }, 2000);
            
            // If for some reason the form doesn't submit, reset after 10 seconds
            setTimeout(() => {
                if (submitBtn.disabled) {
                    btnText.style.display = 'inline';
                    btnLoading.style.display = 'none';
                    submitBtn.disabled = false;
                    
                    formMessage.textContent = "Submission taking longer than expected. Please try again or call (555) 123-4567.";
                    formMessage.className = "form-message error";
                }
            }, 10000);
        });
        
        // Check for URL parameters to show success message
        window.addEventListener('load', function() {
            const urlParams = new URLSearchParams(window.location.search);
            if (urlParams.has('success') && urlParams.get('success') === 'true') {
                formMessage.textContent = "✅ Booking request sent successfully! Shaka will contact you soon to confirm. You should also receive a confirmation email.";
                formMessage.className = "form-message success";
                formMessage.style.display = "block";
                
                // Scroll to booking section
                setTimeout(() => {
                    document.getElementById('booking').scrollIntoView({ behavior: 'smooth' });
                }, 500);
            }
        });
        
        // Smooth scrolling for navigation links
        document.querySelectorAll('nav a').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                
                const targetId = this.getAttribute('href');
                const targetSection = document.querySelector(targetId);
                
                window.scrollTo({
                    top: targetSection.offsetTop - 80,
                    behavior: 'smooth'
                });
                
                // Close mobile menu if open
                if (mainNav.classList.contains('active')) {
                    mainNav.classList.remove('active');
                    mobileMenuBtn.innerHTML = '<i class="fas fa-bars"></i>';
                }
            });
        });
    </script>
</body>
</html>
