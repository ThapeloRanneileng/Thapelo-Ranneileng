<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Thapelo Ranneileng - Portfolio</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Poppins', sans-serif;
        }

        :root {
            --primary-color: #0ef;
            --secondary-color: #1f242d;
            --bg-color: #323946;
            --text-color: #fff;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            background: var(--secondary-color);
            color: var(--text-color);
        }

        /* Header Styles */
        header {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            padding: 20px 10%;
            background: var(--secondary-color);
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 100;
            box-shadow: 0 0 10px rgba(0, 0, 0, 0.2);
        }

        .logo {
            font-size: 25px;
            color: var(--text-color);
            text-decoration: none;
            font-weight: 600;
            cursor: default;
            opacity: 0;
            animation: slideRight 1s ease forwards;
        }

        .logo span {
            color: var(--primary-color);
        }

        .navbar a {
            display: inline-block;
            font-size: 18px;
            color: var(--text-color);
            text-decoration: none;
            font-weight: 500;
            margin-left: 35px;
            transition: .3s;
            opacity: 0;
            animation: slideTop .5s ease forwards;
            animation-delay: calc(.2s * var(--i));
        }

        .navbar a:hover,
        .navbar a.active {
            color: var(--primary-color);
        }

        /* Home Section */
        section {
            min-height: 100vh;
            padding: 100px 10% 0;
        }

        .home {
            display: flex;
            align-items: center;
            justify-content: space-between;
        }

        .home-content {
            max-width: 600px;
        }

        .home-content h3 {
            font-size: 32px;
            font-weight: 700;
            opacity: 0;
            animation: slideBottom 1s ease forwards;
            animation-delay: .7s;
        }

        .home-content h3:nth-of-type(2) {
            margin-bottom: 30px;
            animation: slideTop 1s ease forwards;
            animation-delay: .7s;
        }

        .home-content h3 span {
            color: var(--primary-color);
        }

        .home-content h1 {
            font-size: 56px;
            font-weight: 700;
            margin: -3px 0;
            opacity: 0;
            animation: slideRight 1s ease forwards;
            animation-delay: 1s;
        }

        .home-content p {
            font-size: 16px;
            opacity: 0;
            animation: slideLeft 1s ease forwards;
            animation-delay: 1s;
        }

        .home-img img {
            max-width: 450px;
            border-radius: 50%;
            box-shadow: 0 0 20px var(--primary-color);
            opacity: 0;
            animation: zoomIn 1s ease forwards, floatImage 4s ease-in-out infinite;
            animation-delay: 2s, 3s;
        }

        .social-media a {
            display: inline-flex;
            justify-content: center;
            align-items: center;
            width: 40px;
            height: 40px;
            background: transparent;
            border: 2px solid var(--primary-color);
            border-radius: 50%;
            font-size: 20px;
            color: var(--primary-color);
            text-decoration: none;
            margin: 30px 15px 30px 0;
            transition: .5s ease;
            opacity: 0;
            animation: slideLeft 1s ease forwards;
            animation-delay: calc(.2s * var(--i));
        }

        .social-media a:hover {
            background: var(--primary-color);
            color: var(--secondary-color);
            box-shadow: 0 0 20px var(--primary-color);
        }

        .btn {
            display: inline-block;
            padding: 12px 28px;
            background: var(--primary-color);
            border-radius: 40px;
            box-shadow: 0 0 10px var(--primary-color);
            font-size: 16px;
            color: var(--secondary-color);
            letter-spacing: 1px;
            text-decoration: none;
            font-weight: 600;
            opacity: 0;
            animation: slideTop 1s ease forwards;
            animation-delay: 2s;
        }

        .btn:hover {
            box-shadow: 0 0 20px var(--primary-color);
        }

        /* About Section */
        .about {
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 2rem;
            background: var(--bg-color);
        }

        .about-img img {
            width: 35vw;
            border-radius: 50%;
            box-shadow: 0 0 20px var(--primary-color);
        }

        .about-content h2 {
            text-align: left;
            line-height: 1.2;
        }

        .about-content h3 {
            font-size: 26px;
        }

        .about-content p {
            font-size: 16px;
            margin: 2rem 0 3rem;
        }

        .heading {
            font-size: 45px;
            margin-bottom: 5rem;
            text-align: center;
        }

        .heading span {
            color: var(--primary-color);
        }

        /* Services Section */
        .services h2 {
            margin-bottom: 5rem;
        }

        .services-container {
            display: flex;
            justify-content: center;
            align-items: center;
            flex-wrap: wrap;
            gap: 2rem;
        }

        .services-container .services-box {
            flex: 1 1 30rem;
            background: var(--bg-color);
            padding: 3rem 2rem 4rem;
            border-radius: 2rem;
            text-align: center;
            border: .2rem solid var(--secondary-color);
            transition: .5s ease;
        }

        .services-container .services-box:hover {
            border-color: var(--primary-color);
            transform: scale(1.02);
        }

        .services-box i {
            font-size: 7rem;
            color: var(--primary-color);
        }

        .services-box h3 {
            font-size: 2.6rem;
        }

        .services-box p {
            font-size: 1.6rem;
            margin: 1rem 0 3rem;
        }

        /* Skills Section */
        .skills {
            background: var(--bg-color);
        }

        .skills h2 {
            margin-bottom: 4rem;
        }

        .skills-container {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            align-items: center;
            gap: 2.5rem;
        }

        .skills-box {
            position: relative;
            border-radius: 2rem;
            box-shadow: 0 0 1rem var(--secondary-color);
            overflow: hidden;
            display: flex;
        }

        .skills-box img {
            width: 100%;
            transition: .5s ease;
        }

        .skills-box:hover img {
            transform: scale(1.1);
        }

        .skills-layer {
            position: absolute;
            bottom: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(rgba(0, 0, 0, .1), var(--primary-color));
            display: flex;
            justify-content: center;
            align-items: center;
            flex-direction: column;
            text-align: center;
            padding: 0 4rem;
            transform: translateY(100%);
            transition: .5s ease;
        }

        .skills-box:hover .skills-layer {
            transform: translateY(0);
        }

        .skills-layer h4 {
            font-size: 3rem;
        }

        .skills-layer p {
            font-size: 1.6rem;
            margin: .3rem 0 1rem;
        }

        .skills-layer a {
            display: inline-flex;
            justify-content: center;
            align-items: center;
            width: 5rem;
            height: 5rem;
            background: var(--text-color);
            border-radius: 50%;
        }

        .skills-layer a i {
            font-size: 2rem;
            color: var(--secondary-color);
        }

        /* Contact Section */
        .contact h2 {
            margin-bottom: 3rem;
        }

        .contact form {
            max-width: 70rem;
            margin: 1rem auto;
            text-align: center;
            margin-bottom: 3rem;
        }

        .contact form .input-box {
            display: flex;
            justify-content: space-between;
            flex-wrap: wrap;
        }

        .contact form .input-box input,
        .contact form textarea {
            width: 100%;
            padding: 1.5rem;
            font-size: 1.6rem;
            color: var(--text-color);
            background: var(--bg-color);
            border-radius: .8rem;
            margin: .7rem 0;
        }

        .contact form .input-box input {
            width: 49%;
        }

        .contact form textarea {
            resize: none;
        }

        .contact form .btn {
            margin-top: 2rem;
            cursor: pointer;
        }

        /* Footer */
        .footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            padding: 2rem 9%;
            background: var(--bg-color);
        }

        .footer-text p {
            font-size: 1.6rem;
        }

        .footer-iconTop a {
            display: inline-flex;
            justify-content: center;
            align-items: center;
            padding: .8rem;
            background: var(--primary-color);
            border-radius: .8rem;
            transition: .5s ease;
        }

        .footer-iconTop a:hover {
            box-shadow: 0 0 1rem var(--primary-color);
        }

        .footer-iconTop a i {
            font-size: 2.4rem;
            color: var(--secondary-color);
        }

        /* Animations */
        @keyframes slideRight {
            0% {
                transform: translateX(-100px);
                opacity: 0;
            }
            100% {
                transform: translateX(0);
                opacity: 1;
            }
        }

        @keyframes slideLeft {
            0% {
                transform: translateX(100px);
                opacity: 0;
            }
            100% {
                transform: translateX(0);
                opacity: 1;
            }
        }

        @keyframes slideTop {
            0% {
                transform: translateY(100px);
                opacity: 0;
            }
            100% {
                transform: translateY(0);
                opacity: 1;
            }
        }

        @keyframes slideBottom {
            0% {
                transform: translateY(-100px);
                opacity: 0;
            }
            100% {
                transform: translateY(0);
                opacity: 1;
            }
        }

        @keyframes zoomIn {
            0% {
                transform: scale(0);
                opacity: 0;
            }
            100% {
                transform: scale(1);
                opacity: 1;
            }
        }

        @keyframes floatImage {
            0% {
                transform: translateY(0);
            }
            50% {
                transform: translateY(-24px);
            }
            100% {
                transform: translateY(0);
            }
        }

        /* Responsive Design */
        @media (max-width: 1200px) {
            html {
                font-size: 55%;
            }
        }

        @media (max-width: 991px) {
            .header {
                padding: 2rem 3%;
            }

            section {
                padding: 10rem 3% 2rem;
            }

            .services {
                padding-bottom: 7rem;
            }

            .skills {
                padding-bottom: 7rem;
            }

            .contact {
                min-height: auto;
            }

            .footer {
                padding: 2rem 3%;
            }
        }

        @media (max-width: 768px) {
            .home {
                flex-direction: column;
            }

            .home-content h3 {
                font-size: 2.6rem;
            }

            .home-content h1 {
                font-size: 5rem;
            }

            .home-img img {
                width: 70vw;
                margin-top: 4rem;
            }

            .about {
                flex-direction: column-reverse;
            }

            .about img {
                width: 70vw;
                margin-top: 4rem;
            }

            .services h2 {
                margin-bottom: 3rem;
            }

            .skills h2 {
                margin-bottom: 3rem;
            }

            .skills-container {
                grid-template-columns: repeat(2, 1fr);
            }
        }

        @media (max-width: 617px) {
            .skills-container {
                grid-template-columns: 1fr;
            }
        }

        @media (max-width: 450px) {
            html {
                font-size: 50%;
            }

            .contact form .input-box input {
                width: 100%;
            }
        }

        @media (max-width: 365px) {
            .home-img img {
                width: 90vw;
            }

            .about-img img {
                width: 90vw;
            }

            .footer {
                flex-direction: column-reverse;
            }

            .footer p {
                text-align: center;
                margin-top: 2rem;
            }
        }
    </style>
</head>
<body>
    <!-- Header Section -->
    <header>
        <a href="#" class="logo">Portfolio<span>.</span></a>
        <nav class="navbar">
            <a href="#home" class="active" style="--i:1">Home</a>
            <a href="#about" style="--i:2">About</a>
            <a href="#services" style="--i:3">Services</a>
            <a href="#skills" style="--i:4">Skills</a>
            <a href="#contact" style="--i:5">Contact</a>
        </nav>
    </header>

    <!-- Home Section -->
    <section class="home" id="home">
        <div class="home-content">
            <h3>Hello, It's Me</h3>
            <h1>Thapelo Ranneileng</h1>
            <h3>And I'm a <span>Frontend Developer</span></h3>
            <p>I'm a web Designer with extensive experience for over 3 years. My expertise is to create and design websites, Frontend design, and many more...</p>
            <div class="social-media">
                <a href="#" style="--i:7"><i class="fab fa-facebook-f"></i></a>
                <a href="#" style="--i:8"><i class="fab fa-twitter"></i></a>
                <a href="#" style="--i:9"><i class="fab fa-instagram"></i></a>
                <a href="#" style="--i:10"><i class="fab fa-linkedin-in"></i></a>
            </div>
            <a href="#" class="btn">More About Me</a>
        </div>
        <div class="home-img">
            <img src="https://via.placeholder.com/450x450/323946/0ef?text=Thapelo+R" alt="Thapelo Ranneileng">
        </div>
    </section>

    <!-- About Section -->
    <section class="about" id="about">
        <div class="about-img">
            <img src="https://via.placeholder.com/450x450/323946/0ef?text=About+Me" alt="About Thapelo">
        </div>
        <div class="about-content">
            <h2 class="heading">About <span>Me</span></h2>
            <h3>Frontend Developer</h3>
            <p>I'm a passionate frontend developer with over 3 years of experience creating beautiful and functional websites. I specialize in HTML, CSS, JavaScript, and modern frameworks. My goal is to create user-friendly interfaces that provide exceptional user experiences.</p>
            <a href="#" class="btn">Read More</a>
        </div>
    </section>

    <!-- Services Section -->
    <section class="services" id="services">
        <h2 class="heading">My <span>Services</span></h2>
        <div class="services-container">
            <div class="services-box">
                <i class="fas fa-code"></i>
                <h3>Web Development</h3>
                <p>Creating responsive and modern websites using the latest technologies and best practices.</p>
                <a href="#" class="btn">Read More</a>
            </div>
            <div class="services-box">
                <i class="fas fa-paint-brush"></i>
                <h3>Web Design</h3>
                <p>Designing visually appealing and user-friendly interfaces that enhance user experience.</p>
                <a href="#" class="btn">Read More</a>
            </div>
            <div class="services-box">
                <i class="fas fa-mobile-alt"></i>
                <h3>Responsive Design</h3>
                <p>Ensuring websites look great and function perfectly on all devices and screen sizes.</p>
                <a href="#" class="btn">Read More</a>
            </div>
        </div>
    </section>

    <!-- Skills Section -->
    <section class="skills" id="skills">
        <h2 class="heading">My <span>Skills</span></h2>
        <div class="skills-container">
            <div class="skills-box">
                <img src="https://via.placeholder.com/400x300/1f242d/0ef?text=HTML+CSS" alt="HTML CSS">
                <div class="skills-layer">
                    <h4>HTML & CSS</h4>
                    <p>Creating structured and styled web pages with modern techniques.</p>
                    <a href="#"><i class="fas fa-external-link-alt"></i></a>
                </div>
            </div>
            <div class="skills-box">
                <img src="https://via.placeholder.com/400x300/1f242d/0ef?text=JavaScript" alt="JavaScript">
                <div class="skills-layer">
                    <h4>JavaScript</h4>
                    <p>Adding interactivity and dynamic functionality to websites.</p>
                    <a href="#"><i class="fas fa-external-link-alt"></i></a>
                </div>
            </div>
            <div class="skills-box">
                <img src="https://via.placeholder.com/400x300/1f242d/0ef?text=React" alt="React">
                <div class="skills-layer">
                    <h4>React</h4>
                    <p>Building modern, component-based user interfaces.</p>
                    <a href="#"><i class="fas fa-external-link-alt"></i></a>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contact">
        <h2 class="heading">Contact <span>Me</span></h2>
        <form action="#">
            <div class="input-box">
                <input type="text" placeholder="Full Name">
                <input type="email" placeholder="Email Address">
            </div>
            <div class="input-box">
                <input type="number" placeholder="Mobile Number">
                <input type="text" placeholder="Email Subject">
            </div>
            <textarea name="" id="" cols="30" rows="10" placeholder="Your Message"></textarea>
            <input type="submit" value="Send Message" class="btn">
        </form>
    </section>

    <!-- Footer Section -->
    <footer class="footer">
        <div class="footer-text">
            <p>Copyright &copy; 2023 by Thapelo Ranneileng | All Rights Reserved.</p>
        </div>
        <div class="footer-iconTop">
            <a href="#home"><i class="fas fa-arrow-up"></i></a>
        </div>
    </footer>

    <script>
        // Highlight active navigation link
        let sections = document.querySelectorAll('section');
        let navLinks = document.querySelectorAll('header nav a');

        window.onscroll = () => {
            sections.forEach(sec => {
                let top = window.scrollY;
                let offset = sec.offsetTop - 150;
                let height = sec.offsetHeight;
                let id = sec.getAttribute('id');

                if(top >= offset && top < offset + height) {
                    navLinks.forEach(links => {
                        links.classList.remove('active');
                        document.querySelector('header nav a[href*=' + id + ']').classList.add('active');
                    });
                }
            });
        };
    </script>
</body>
</html>
