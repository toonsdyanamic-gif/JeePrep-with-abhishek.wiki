<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ABHISHEK | Empowering Minds • Guiding Success</title>
    <style>
        :root {
            --primary: #1d3557;
            --accent: #d97706;
            --secondary: #457b9d;
            --bg-light: #f8fafc;
            --text-dark: #0f172a;
            --card-bg: #ffffff;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: var(--bg-light);
            color: var(--text-dark);
            line-height: 1.6;
            overflow-x: hidden;
        }

        /* Navigation Header */
        header {
            background-color: var(--primary);
            color: white;
            padding: 1rem 5%;
            position: sticky;
            top: 0;
            z-index: 100;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
        }

        .logo {
            font-size: 1.5rem;
            font-weight: bold;
            letter-spacing: 1px;
            color: #ffffff;
        }

        .logo span {
            color: var(--accent);
        }

        nav a {
            color: #e2e8f0;
            text-decoration: none;
            margin-left: 1.5rem;
            font-weight: 500;
            transition: color 0.3s;
        }

        nav a:hover {
            color: var(--accent);
        }

        /* Main Page Content */
        section {
            padding: 4rem 5%;
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-title {
            text-align: center;
            font-size: 2.2rem;
            color: var(--primary);
            margin-bottom: 2.5rem;
            position: relative;
        }

        .section-title::after {
            content: '';
            display: block;
            width: 60px;
            height: 4px;
            background: var(--accent);
            margin: 8px auto 0;
            border-radius: 2px;
        }

        /* Hero Homepage Section */
        .hero {
            text-align: center;
            padding: 5rem 5%;
            background: linear-gradient(135deg, #1d3557, #457b9d);
            color: white;
            border-bottom-left-radius: 30px;
            border-bottom-right-radius: 30px;
        }

        .hero h1 {
            font-size: 2.8rem;
            margin-bottom: 1rem;
        }

        .hero p {
            font-size: 1.2rem;
            color: #cbd5e1;
        }

        /* Founder Section */
        .founder-card {
            background: var(--card-bg);
            border-radius: 16px;
            box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.05);
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            padding: 2.5rem;
            gap: 2.5rem;
        }

        .founder-img {
            flex: 1 1 280px;
            max-width: 300px;
            height: 380px;
            border-radius: 12px;
            object-fit: cover;
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
        }

        .founder-info {
            flex: 2 1 400px;
        }

        .founder-info h3 {
            font-size: 1.8rem;
            color: var(--primary);
            margin-bottom: 0.3rem;
        }

        .founder-info h4 {
            color: var(--accent);
            margin-bottom: 1rem;
            font-weight: 600;
        }

        /* Resource Grid (Formulas & PYQs) */
        .resource-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 1.5rem;
        }

        .card {
            background: var(--card-bg);
            border-radius: 12px;
            padding: 1.5rem;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.05);
            border: 1px solid #e2e8f0;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .card h4 {
            color: var(--primary);
        }

        .pdf-btn {
            background-color: var(--accent);
            color: white;
            padding: 0.5rem 1rem;
            text-decoration: none;
            border-radius: 6px;
            font-size: 0.9rem;
            font-weight: 600;
            transition: background 0.3s;
        }

        .pdf-btn:hover {
            background-color: #b45309;
        }

        /* Accordion Structure for DPPs */
        .accordion-item {
            background: var(--card-bg);
            border-radius: 10px;
            margin-bottom: 1rem;
            border: 1px solid #e2e8f0;
            overflow: hidden;
        }

        .accordion-header {
            width: 100%;
            padding: 1.2rem 1.5rem;
            background: none;
            border: none;
            text-align: left;
            font-size: 1.1rem;
            font-weight: 600;
            color: var(--primary);
            cursor: pointer;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .accordion-content {
            display: none;
            padding: 1rem 1.5rem;
            background-color: #f1f5f9;
            border-top: 1px solid #e2e8f0;
        }

        .dpp-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0.75rem 0;
            border-bottom: 1px dashed #cbd5e1;
        }

        .dpp-item:last-child {
            border-bottom: none;
        }

        footer {
            background: var(--primary);
            color: #94a3b8;
            text-align: center;
            padding: 2rem;
            margin-top: 4rem;
        }

        @media (max-width: 768px) {
            .hero h1 { font-size: 2rem; }
            .founder-card { text-align: center; justify-content: center; }
        }
    </style>
</head>
<body>

    <!-- HEADER NAVIGATION -->
    <header>
        <div class="logo">ABHISHEK <span>ACADEMY</span></div>
        <nav>
            <a href="#home">Home</a>
            <a href="#about">About Founder</a>
            <a href="#formulas">Formula Sheets</a>
            <a href="#dpp">DPPs</a>
            <a href="#pyq">JEE PYQs</a>
        </nav>
    </header>

    <!-- 1. HERO HOMEPAGE -->
    <section id="home" class="hero">
        <h1>EMPOWERING MINDS • GUIDING SUCCESS</h1>
        <p>Comprehensive Physics Resources, Daily Practice Papers, and PYQs for JEE Preparation.</p>
    </section>

    <!-- 2. FOUNDER PROFILE SECTION -->
    <section id="about">
        <h2 class="section-title">About the Founder</h2>
        <div class="founder-card">
            <img src="founder.jpg" alt="Abhishek Sir - Founder" class="founder-img">
            <div class="founder-info">
                <h3>Abhishek Sir</h3>
                <h4>Founder & Lead Mathematics Faculty</h4>
                <p>Dedicated to simplifying competitive physics for JEE Main & Advanced aspirants. With years of coaching experience, Abhishek Sir specializes in graphical analysis, conceptual problem solving, and systematic study strategies.</p>
            </div>
        </div>
    </section>

    <!-- 3. FORMULA SHEETS SECTION -->
    <section id="formulas">
        <h2 class="section-title">Chapter-wise Formula Sheets</h2>
        <div class="resource-grid">
            <div class="card">
                <div>
                    <h4>Kinematics</h4>
                    <small>Class 11th - Formula & Graphs PDF</small>
                </div>
                <a href="#" class="pdf-btn" download>PDF</a>
            </div>
            <div class="card">
                <div>
                    <h4>Laws of Motion</h4>
                    <small>Class 11th - Friction & FBD PDF</small>
                </div>
                <a href="#" class="pdf-btn" download>PDF</a>
            </div>
            <div class="card">
                <div>
                    <h4>Work, Energy & Power</h4>
                    <small>Class 11th - Complete Summary PDF</small>
                </div>
                <a href="#" class="pdf-btn" download>PDF</a>
            </div>
            <div class="card">
                <div>
                    <h4>Electrostatics</h4>
                    <small>Class 12th - Fields & Potential PDF</small>
                </div>
                <a href="#" class="pdf-btn" download>PDF</a>
            </div>
        </div>
    </section>

    <!-- 4. CHAPTER-WISE DPPs WITH INSIDE TOPICS -->
    <section id="dpp">
        <h2 class="section-title">Daily Practice Papers (DPPs)</h2>

        <!-- Chapter 1 -->
        <div class="accordion-item">
            <button class="accordion-header" onclick="toggleAccordion(this)">
                <span>Chapter 1: Kinematics</span>
                <span>▼</span>
            </button>
            <div class="accordion-content">
                <div class="dpp-item">
                    <span>DPP No. 30: Graphical Analysis & Motion Graphs</span>
                    <a href="#" class="pdf-btn" target="_blank">View PDF</a>
                </div>
                <div class="dpp-item">
                    <span>DPP No. 31: 1D Motion & Uniform Acceleration</span>
                    <a href="#" class="pdf-btn" target="_blank">View PDF</a>
                </div>
                <div class="dpp-item">
                    <span>DPP No. 32: Projectile Motion & Relative Velocity</span>
                    <a href="#" class="pdf-btn" target="_blank">View PDF</a>
                </div>
            </div>
        </div>

        <!-- Chapter 2 -->
        <div class="accordion-item">
            <button class="accordion-header" onclick="toggleAccordion(this)">
                <span>Chapter 2: Laws of Motion</span>
                <span>▼</span>
            </button>
            <div class="accordion-content">
                <div class="dpp-item">
                    <span>DPP No. 01: Free Body Diagrams & Pulleys</span>
                    <a href="#" class="pdf-btn" target="_blank">View PDF</a>
                </div>
                <div class="dpp-item">
                    <span>DPP No. 02: Friction & Circular Motion</span>
                    <a href="#" class="pdf-btn" target="_blank">View PDF</a>
                </div>
            </div>
        </div>
    </section>

    <!-- 5. JEE PYQ SECTION -->
    <section id="pyq">
        <h2 class="section-title">JEE Previous Year Questions (PYQs)</h2>
        <div class="resource-grid">
            <div class="card">
                <div>
                    <h4>Kinematics PYQs</h4>
                    <small>JEE Main & Advanced PDF</small>
                </div>
                <a href="#" class="pdf-btn" target="_blank">Download PDF</a>
            </div>
            <div class="card">
                <div>
                    <h4>Laws of Motion PYQs</h4>
                    <small>JEE Main & Advanced PDF</small>
                </div>
                <a href="#" class="pdf-btn" target="_blank">Download PDF</a>
            </div>
            <div class="card">
                <div>
                    <h4>Rotational Dynamics PYQs</h4>
                    <small>JEE Main & Advanced PDF</small>
                </div>
                <a href="#" class="pdf-btn" target="_blank">Download PDF</a>
            </div>
        </div>
    </section>

    <footer>
        <p>&copy; 2026 ABHISHEK - Empowering Minds • Guiding Success. All rights reserved.</p>
    </footer>

    <script>
        // Accordion function for DPP topics inside chapters
        function toggleAccordion(headerElement) {
            const content = headerElement.nextElementSibling;
            const isVisible = content.style.display === 'block';

            document.querySelectorAll('.accordion-content').forEach(el => el.style.display = 'none');

            if (!isVisible) {
                content.style.display = 'block';
            }
        }
    </script>
</body>
</html>
