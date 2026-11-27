
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>My Personal Website</title>

    <style>
        * {
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #ffe3f0, #fff7fb, #ffc5df);
            margin: 0;
            padding: 0;
            color: #71304f;
            position: relative;
            overflow-x: hidden;
        }

        /* STATIONARY BACKGROUND WAVES */
        body::before,
        body::after {
            content: "";
            position: fixed;
            width: 180px;
            height: 180px;
            z-index: 0;
            pointer-events: none;
            background: linear-gradient(
                135deg,
                #ff1685,
                #ff8fbd,
                #ffc5df
            );
        }

        /* UPPER RIGHT WAVE */
        body::before {
            top: -65px;
            right: -65px;
            border-radius: 30% 70% 65% 35% / 35% 35% 65% 65%;
        }

        /* LOWER LEFT WAVE */
        body::after {
            bottom: -65px;
            left: -65px;
            border-radius: 70% 30% 35% 65% / 65% 65% 35% 35%;
        }

        /* KEEP CONTENT ABOVE BACKGROUND WAVES */
        header, nav, section, footer {
            position: relative;
            z-index: 1;
        }

        /* HEADER */
        header {
            background: linear-gradient(120deg, #ff1685, #ed4fa0, #ff1685);
            color: white;
            text-align: center;
            padding: 40px 15px;
            border-bottom: 7px solid #c90062;
            box-shadow: 0 8px 20px rgba(201, 0, 98, 0.25);
            position: relative;
            overflow: hidden;
        }

        /* STATIONARY WAVES INSIDE HEADER */
        header::before,
        header::after {
            content: "";
            position: absolute;
            width: 110px;
            height: 110px;
            background: linear-gradient(
                135deg,
                #ff8fbd,
                #ffc5df
            );
            pointer-events: none;
            z-index: 0;
        }

        /* HEADER UPPER RIGHT WAVE */
        header::before {
            top: -45px;
            right: -35px;
            border-radius: 30% 70% 65% 35% / 35% 35% 65% 65%;
        }

        /* HEADER LOWER LEFT WAVE */
        header::after {
            bottom: -45px;
            left: -35px;
            border-radius: 70% 30% 35% 65% / 65% 65% 35% 35%;
        }

        header h1 {
            position: relative;
            z-index: 1;
            letter-spacing: 3px;
            text-shadow: 2px 3px 5px rgba(120, 0, 55, 0.25);
            animation: floatTitle 3s ease-in-out infinite;
        }

        /* NAVIGATION */
        nav {
            background-color: #ffd0e5;
            text-align: center;
            padding: 20px 10px;
            border-bottom: 3px solid #ff8fbd;
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 15px;
            flex-wrap: nowrap;
        }

        nav a {
            display: inline-block;
            color: #c90062;
            text-decoration: none;
            margin: 0;
            font-weight: bold;
            padding: 13px 25px;
            border: 2px solid #ff1685;
            border-radius: 15px;
            background-color: #ffffff;
            box-shadow: 0 5px 0 #f5a0c5;
            transition: 0.3s;
        }

        nav a:hover {
            background-color: #ff1685;
            color: white;
            transform: translateY(-5px);
            box-shadow: 0 9px 15px rgba(201, 0, 98, 0.25);
        }

        /* PAGE BOXES */
        section {
            background: linear-gradient(145deg, #ffffff, #fff0f7);
            margin: 45px auto;
            padding: 40px;
            max-width: 800px;
            min-height: 300px;
            border: 3px solid #ffacd0;
            border-radius: 25px;
            box-shadow: 0 10px 25px rgba(201, 0, 98, 0.12);
        }

        /* DECORATIVE OUTER FRAME */
        #about, #contact {
            border: 5px double #ff1685;
            outline: 3px solid #ffacd0;
            outline-offset: 8px;
            border-radius: 28px;
            box-shadow:
                0 10px 25px rgba(201, 0, 98, 0.18),
                inset 0 0 15px #ffe3f0;
        }

        /* HEADINGS */
        h2 {
            color: #e60070;
            border-bottom: 3px solid #ffacd0;
            padding-bottom: 12px;
        }

        p {
            line-height: 1.8;
        }

        strong {
            color: #d00065;
        }

        /* PAGE DISPLAY */
        .page {
            display: none;
        }

        .page.active {
            display: block;
            animation: fadeIn 0.8s ease;
        }

        /* FOOTER */
        footer {
            background: linear-gradient(120deg, #ff1685, #ed4fa0, #ff1685);
            color: white;
            text-align: center;
            padding: 15px;
            border-top: 6px solid #c90062;
            box-shadow: 0 -5px 15px rgba(201, 0, 98, 0.15);
        }

        /* ANIMATIONS */
        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(25px);
            }

            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes floatTitle {
            0%, 100% {
                transform: translateY(0);
            }

            50% {
                transform: translateY(-7px);
            }
        }

        /* MOBILE DESIGN */
        @media (max-width: 600px) {
            header h1 {
                font-size: 25px;
            }

            nav {
                gap: 6px;
                padding: 15px 5px;
            }

            nav a {
                margin: 0;
                padding: 11px 10px;
                font-size: 12px;
            }

            section {
                margin: 30px 22px;
                padding: 25px;
            }

            body::before,
            body::after {
                width: 100px;
                height: 100px;
            }

            header::before,
            header::after {
                width: 75px;
                height: 75px;
            }
        }
    </style>
</head>

<body>

    <!-- HEADER -->
    <header>
        <h1>MY PERSONAL WEBSITE</h1>
    </header>

    <!-- NAVIGATION -->
    <nav>
        <a href="#home" onclick="showPage('home')">Home</a>
        <a href="#about" onclick="showPage('about')">About Me</a>
        <a href="#contact" onclick="showPage('contact')">Contact Me</a>
    </nav>

    <!-- HOME PAGE -->
    <section id="home" class="page active">

        <h2>Hi, I am Arian Kate M. Estanioso!</h2>

        <p>
            I welcome you to explore my personal website, where I share my interests, abilities, experiences, and ambitions. I hope this website gives you a better understanding of who I am.
        </p>

    </section>

    <!-- ABOUT ME PAGE -->
    <section id="about" class="page">

        <h2>ABOUT ME</h2>

        <p>Get to know more about me through the following information.</p>

        <p><strong>Name:</strong> Arian Kate M. Estanioso</p>
        <p><strong>Age:</strong> 15</p>
        <p><strong>Address:</strong> Purok Mary Help, Davao City</p>
        <p><strong>Talent:</strong> My talents are singing and dancing.</p>
        <p><strong>Hobbies:</strong> My hobbies include watching movies, reading books, playing badminton, listening to music, and doing household chores.</p>
        <p><strong>Life Motto:</strong> “Do the best you can until you know better. Then when you know better, do better.”</p>

    </section>

    <!-- CONTACT ME PAGE -->
    <section id="contact" class="page">

        <h2>CONTACT ME</h2>

        <p>Thank you for visiting my personal website.</p>

        <p><strong>Email:</strong> ariankate.estanioso8102011@gmail.com</p>
        <p><strong>Facebook:</strong> Arian Kate Estanioso</p>

    </section>

    <!-- FOOTER -->
    <footer>
        <p>© 2026 Arian Kate M. Estanioso. All Rights Reserved.</p>
    </footer>

    <!-- JAVASCRIPT -->
    <script>
        function showPage(pageId) {
            let pages = document.querySelectorAll(".page");

            pages.forEach(function(page) {
                page.classList.remove("active");
            });

            document.getElementById(pageId).classList.add("active");
        }
    </script>

</body>
</html>