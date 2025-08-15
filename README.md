<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Taekwondo.13 - Villa Elvira | Escuela Centro Profesional de Taekwondo ITF</title>
    <meta name="description" content="Club de Taekwondo ITF en Villa Elvira, La Plata. Clases para todas las edades con Sabonim Jhoanna Coria. Disciplina, respeto y superación personal.">
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary-color: #1a1a2e;
            --secondary-color: #16213e;
            --accent-color: #e94560;
            --gold-color: #ffd700;
            --white: #ffffff;
            --light-gray: #f8f9fa;
            --dark-gray: #343a40;
            --gradient: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: var(--dark-gray);
        }

        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            background: rgba(26, 26, 46, 0.95);
            backdrop-filter: blur(10px);
            z-index: 1000;
            padding: 1rem 0;
            transition: all 0.3s ease;
        }

        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 2rem;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: bold;
            color: var(--gold-color);
            text-decoration: none;
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        .nav-links a {
            color: var(--white);
            text-decoration: none;
            transition: color 0.3s ease;
            font-weight: 500;
        }

        .nav-links a:hover {
            color: var(--gold-color);
        }

        .mobile-menu {
            display: none;
            flex-direction: column;
            cursor: pointer;
        }

        .mobile-menu span {
            width: 25px;
            height: 3px;
            background: var(--white);
            margin: 3px 0;
            transition: 0.3s;
        }

        /* Hero Section */
        .hero {
            height: 100vh;
            background: linear-gradient(rgba(26, 26, 46, 0.8), rgba(22, 33, 62, 0.8)), url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 800"><rect fill="%23f0f0f0" width="1200" height="800"/><text x="600" y="400" font-family="Arial" font-size="48" fill="%23666" text-anchor="middle" dominant-baseline="middle">Taekwondo Training</text></svg>');
            background-size: cover;
            background-position: center;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: var(--white);
            position: relative;
        }

        .hero-content {
            max-width: 800px;
            padding: 0 2rem;
        }

        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 1rem;
            font-weight: 700;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
        }

        .hero p {
            font-size: 1.3rem;
            margin-bottom: 2rem;
            opacity: 0.9;
        }

        .cta-buttons {
            display: flex;
            gap: 1rem;
            justify-content: center;
            flex-wrap: wrap;
        }

        .btn {
            padding: 1rem 2rem;
            border: none;
            border-radius: 50px;
            font-size: 1.1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            text-decoration: none;
            display: inline-block;
        }

        .btn-primary {
            background: var(--accent-color);
            color: var(--white);
        }

        .btn-secondary {
            background: transparent;
            color: var(--white);
            border: 2px solid var(--gold-color);
        }

        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(0,0,0,0.2);
        }

        /* Sections */
        section {
            padding: 5rem 0;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 2rem;
        }

        .section-title {
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 3rem;
            color: var(--primary-color);
            position: relative;
        }

        .section-title::after {
            content: '';
            width: 80px;
            height: 4px;
            background: var(--accent-color);
            position: absolute;
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
        }

        /* Philosophy Section */
        .philosophy {
            background: var(--light-gray);
        }

        .philosophy-content {
            text-align: center;
            max-width: 900px;
            margin: 0 auto;
        }

        .philosophy-quote {
            font-size: 1.2rem;
            font-style: italic;
            line-height: 1.8;
            margin-bottom: 2rem;
            color: var(--secondary-color);
            padding: 2rem;
            background: var(--white);
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            position: relative;
        }

        .philosophy-quote::before {
            content: '"';
            font-size: 4rem;
            color: var(--accent-color);
            position: absolute;
            top: -10px;
            left: 20px;
        }

        /* Classes Section */
        .classes-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .class-card {
            background: var(--white);
            border-radius: 15px;
            padding: 2rem;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            transition: transform 0.3s ease;
            position: relative;
            overflow: hidden;
        }

        .class-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 5px;
            background: var(--gradient);
        }

        .class-card:hover {
            transform: translateY(-10px);
        }

        .class-time {
            background: var(--accent-color);
            color: var(--white);
            padding: 0.5rem 1rem;
            border-radius: 25px;
            font-weight: bold;
            display: inline-block;
            margin-bottom: 1rem;
        }

        .class-age {
            color: var(--gold-color);
            font-weight: bold;
            margin-bottom: 1rem;
        }

        .class-card h3 {
            color: var(--primary-color);
            margin-bottom: 1rem;
            font-size: 1.5rem;
        }

        /* Benefits Section */
        .benefits {
            background: var(--gradient);
            color: var(--white);
        }

        .benefits .section-title {
            color: var(--white);
        }

        .benefits-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .benefit-item {
            text-align: center;
            padding: 2rem;
            background: rgba(255,255,255,0.1);
            border-radius: 15px;
            backdrop-filter: blur(10px);
        }

        .benefit-icon {
            font-size: 3rem;
            color: var(--gold-color);
            margin-bottom: 1rem;
        }

        /* Instructors Section */
        .instructors-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 3rem;
            margin-top: 3rem;
        }

        .instructor-card {
            background: var(--white);
            border-radius: 15px;
            padding: 2rem;
            text-align: center;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            position: relative;
        }

        .instructor-photo {
            width: 150px;
            height: 150px;
            border-radius: 50%;
            margin: 0 auto 1rem;
            background: var(--gradient);
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--white);
            font-size: 4rem;
        }

        .rank-badge {
            background: var(--gold-color);
            color: var(--primary-color);
            padding: 0.3rem 1rem;
            border-radius: 15px;
            font-weight: bold;
            font-size: 0.9rem;
            margin-bottom: 1rem;
            display: inline-block;
        }

        /* Contact Section */
        .contact {
            background: var(--light-gray);
        }

        .contact-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 3rem;
            margin-top: 3rem;
        }

        .contact-info {
            background: var(--white);
            padding: 2rem;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
        }

        .contact-item {
            display: flex;
            align-items: center;
            margin-bottom: 1.5rem;
        }

        .contact-icon {
            font-size: 1.5rem;
            color: var(--accent-color);
            margin-right: 1rem;
            width: 30px;
        }

        .inscription-form {
            background: var(--white);
            padding: 2rem;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 600;
            color: var(--primary-color);
        }

        .form-group input,
        .form-group select {
            width: 100%;
            padding: 1rem;
            border: 2px solid #e9ecef;
            border-radius: 10px;
            font-size: 1rem;
            transition: border-color 0.3s ease;
        }

        .form-group input:focus,
        .form-group select:focus {
            outline: none;
            border-color: var(--accent-color);
        }

        /* Footer */
        footer {
            background: var(--primary-color);
            color: var(--white);
            text-align: center;
            padding: 3rem 0 1rem;
        }

        .social-links {
            margin-bottom: 2rem;
        }

        .social-links a {
            color: var(--white);
            font-size: 1.5rem;
            margin: 0 1rem;
            transition: color 0.3s ease;
        }

        .social-links a:hover {
            color: var(--gold-color);
        }

        /* Responsive Design */
        @media (max-width: 768px) {
            .nav-links {
                display: none;
            }

            .mobile-menu {
                display: flex;
            }

            .hero h1 {
                font-size: 2.5rem;
            }

            .hero p {
                font-size: 1.1rem;
            }

            .cta-buttons {
                flex-direction: column;
                align-items: center;
            }

            .classes-grid,
            .benefits-grid,
            .instructors-grid,
            .contact-grid {
                grid-template-columns: 1fr;
            }
        }

        /* Scroll animations */
        .fade-in {
            opacity: 0;
            transform: translateY(30px);
            transition: all 0.6s ease;
        }

        .fade-in.visible {
            opacity: 1;
            transform: translateY(0);
        }
    </style>
</head>
<body>
    <!-- Navigation -->
    <nav id="navbar">
        <div class="nav-container">
            <a href="#home" class="logo">Taekwondo.13</a>
            <ul class="nav-links">
                <li><a href="#home">Inicio</a></li>
                <li><a href="#about">Nosotros</a></li>
                <li><a href="#classes">Clases</a></li>
                <li><a href="#benefits">Beneficios</a></li>
                <li><a href="#instructors">Instructores</a></li>
                <li><a href="#contact">Contacto</a></li>
            </ul>
            <div class="mobile-menu">
                <span></span>
                <span></span>
                <span></span>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="hero">
        <div class="hero-content">
            <h1>Taekwondo.13</h1>
            <p>Escuela Centro Profesional de Taekwondo ITF - Villa Elvira</p>
            <p>Más de 5 años formando alumnos en el camino de la disciplina, respeto y superación personal</p>
            <div class="cta-buttons">
                <a href="#contact" class="btn btn-primary">Inscribite Ahora</a>
                <a href="#classes" class="btn btn-secondary">Semana Gratuita</a>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="philosophy">
        <div class="container">
            <h2 class="section-title fade-in">Nuestra Filosofía</h2>
            <div class="philosophy-content">
                <div class="philosophy-quote fade-in">
                    El Taekwondo ITF no es solo un arte marcial: es un camino de vida. A través de la disciplina, aprendemos a dominar nuestro cuerpo y nuestra mente; con el respeto, valoramos a quienes nos rodean y honramos nuestras tradiciones; mediante la superación personal, nos enfrentamos a nuestros límites y nos esforzamos por crecer cada día; y con los sólidos valores del Taekwondo, forjamos carácter, integridad y responsabilidad, convirtiendo cada entrenamiento en una lección que trasciende el dojang.
                </div>
                <div class="fade-in">
                    <h3 style="color: var(--primary-color); margin-bottom: 1rem;">Nuestra Historia</h3>
                    <p>El Club Taekwon-Do 120 y 75 en Villa Elvira lleva más de 5 años formando alumnos de todas las edades en el camino del Taekwondo ITF. Nuestro Dojang es un espacio de respeto, aprendizaje y superación personal, donde cada entrenamiento no solo fortalece el cuerpo, sino también la mente y el carácter.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Classes Section -->
    <section id="classes">
        <div class="container">
            <h2 class="section-title fade-in">Clases y Horarios</h2>
            <div class="classes-grid">
                <div class="class-card fade-in">
                    <div class="class-time">Lunes y Miércoles - 18:00 hrs</div>
                    <div class="class-age">4 a 6 años</div>
                    <h3>Preescolar</h3>
                    <p><strong>Descripción:</strong> Introducción al Taekwondo con juegos, coordinación y actividades lúdicas que fomentan concentración y respeto.</p>
                    <p><strong>Beneficios:</strong> Mejora la motricidad, socialización, disciplina temprana y confianza en sí mismos.</p>
                </div>
                <div class="class-card fade-in">
                    <div class="class-time">Lunes y Miércoles - 19:00 hrs</div>
                    <div class="class-age">7 a 12 años</div>
                    <h3>Niños</h3>
                    <p><strong>Descripción:</strong> Clases dinámicas que combinan técnicas básicas de Taekwondo ITF, juegos de reacción y pequeños retos.</p>
                    <p><strong>Beneficios:</strong> Desarrollo físico integral, control emocional, trabajo en equipo y hábitos de respeto.</p>
                </div>
                <div class="class-card fade-in">
                    <div class="class-time">Lunes y Miércoles - 20:00 hrs</div>
                    <div class="class-age">13 años en adelante</div>
                    <h3>Juveniles y Adultos</h3>
                    <p><strong>Descripción:</strong> Entrenamientos completos de Taekwondo ITF, perfeccionando técnicas, formas (tuls) y combates, con enfoque en disciplina y superación personal.</p>
                    <p><strong>Beneficios:</strong> Mejora de fuerza, flexibilidad, autoconfianza, resistencia y gestión del estrés.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Benefits Section -->
    <section id="benefits" class="benefits">
        <div class="container">
            <h2 class="section-title fade-in">Beneficios del Taekwondo ITF</h2>
            <div class="benefits-grid">
                <div class="benefit-item fade-in">
                    <div class="benefit-icon"><i class="fas fa-running"></i></div>
                    <h3>Coordinación y Motricidad</h3>
                    <p>Mejora la agilidad, equilibrio y control corporal</p>
                </div>
                <div class="benefit-item fade-in">
                    <div class="benefit-icon"><i class="fas fa-heart"></i></div>
                    <h3>Autoconfianza</h3>
                    <p>Los logros y progresos refuerzan la seguridad en uno mismo</p>
                </div>
                <div class="benefit-item fade-in">
                    <div class="benefit-icon"><i class="fas fa-hands-helping"></i></div>
                    <h3>Disciplina y Respeto</h3>
                    <p>Valores que trascienden el entrenamiento y se aplican en la vida diaria</p>
                </div>
                <div class="benefit-item fade-in">
                    <div class="benefit-icon"><i class="fas fa-shield-alt"></i></div>
                    <h3>Defensa Personal</h3>
                    <p>Técnicas efectivas para aumentar la seguridad personal</p>
                </div>
                <div class="benefit-item fade-in">
                    <div class="benefit-icon"><i class="fas fa-trophy"></i></div>
                    <h3>Sistema de Progresión</h3>
                    <p>Cinturones de colores que reflejan el crecimiento técnico y personal</p>
                </div>
                <div class="benefit-item fade-in">
                    <div class="benefit-icon"><i class="fas fa-medal"></i></div>
                    <h3>Preparación Competitiva</h3>
                    <p>Entrenamiento específico para torneos y competencias</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Instructors Section -->
    <section id="instructors">
        <div class="container">
            <h2 class="section-title fade-in">Nuestros Instructores</h2>
            <div class="instructors-grid">
                <div class="instructor-card fade-in">
                    <div class="instructor-photo">
                        <i class="fas fa-user-circle"></i>
                    </div>
                    <div class="rank-badge">4° Dan</div>
                    <h3>Sabonim Jhoanna Coria</h3>
                    <p><strong>Instructora Principal</strong></p>
                    <p>Con años de experiencia en Taekwondo ITF y competencias a nivel mundial. Su trayectoria asegura que cada alumno reciba una enseñanza de alto nivel, combinando técnica, disciplina y filosofía del arte marcial.</p>
                </div>
                <div class="instructor-card fade-in">
                    <div class="instructor-photo">
                        <i class="fas fa-user-circle"></i>
                    </div>
                    <div class="rank-badge">1° Dan</div>
                    <h3>Sabon Micaela Rodríguez</h3>
                    <p><strong>Instructora</strong></p>
                    <p>Forma parte del equipo de instructores que acompaña el progreso de los alumnos y garantiza entrenamientos seguros y motivadores, siempre bajo la guía y supervisión de Sabonim Jhoanna.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="contact">
        <div class="container">
            <h2 class="section-title fade-in">Contacto e Inscripción</h2>
            <div class="contact-grid">
                <div class="contact-info fade-in">
                    <h3 style="color: var(--primary-color); margin-bottom: 2rem;">Información de Contacto</h3>
                    <div class="contact-item">
                        <i class="fas fa-phone contact-icon"></i>
                        <div>
                            <strong>Teléfonos / WhatsApp:</strong><br>
                            221-695-7529<br>
                            221-505-8426
                        </div>
                    </div>
                    <div class="contact-item">
                        <i class="fas fa-map-marker-alt contact-icon"></i>
                        <div>
                            <strong>Ubicación:</strong><br>
                            Dojang del Club Villa Elvira<br>
                            Esquina de 120 y 75, Villa Elvira, La Plata
                        </div>
                    </div>
                    <div class="contact-item">
                        <i class="fab fa-instagram contact-icon"></i>
                        <div>
                            <strong>Instagram:</strong><br>
                            <a href="https://www.instagram.com/taekwondo.13v/" target="_blank" style="color: var(--accent-color);">@taekwondo.13v</a>
                        </div>
                    </div>
                </div>
                <div class="inscription-form fade-in">
                    <h3 style="color: var(--primary-color); margin-bottom: 2rem;">Formulario de Inscripción</h3>
                    <form>
                        <div class="form-group">
                            <label for="nombre">Nombre del alumno:</label>
                            <input type="text" id="nombre" name="nombre" required>
                        </div>
                        <div class="form-group">
                            <label for="edad">Edad:</label>
                            <input type="number" id="edad" name="edad" min="4" max="99" required>
                        </div>
                        <div class="form-group">
                            <label for="clase">Clase a la que desea inscribirse:</label>
                            <select id="clase" name="clase" required>
                                <option value="">Selecciona una clase</option>
                                <option value="preescolar">Preescolar (4-6 años) - Lunes y Miércoles 18:00 hrs</option>
                                <option value="niños">Niños (7-12 años) - Lunes y Miércoles 19:00 hrs</option>
                                <option value="juveniles-adultos">Juveniles y Adultos (13+ años) - Lunes y Miércoles 20:00 hrs</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label for="telefono">Teléfono de contacto:</label>
                            <input type="tel" id="telefono" name="telefono" required>
                        </div>
                        <button type="submit" class="btn btn-primary" style="width: 100%;">Enviar Inscripción</button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="social-links">
                <a href="https://www.instagram.com/taekwondo.13v/" target="_blank"><i class="fab fa-instagram"></i></a>
                <a href="https://wa.me/5492216957529" target="_blank"><i class="fab fa-whatsapp"></i></a>
            </div>
            <p>&copy; 2025 Taekwondo.13 - Escuela Centro Profesional de Taekwondo ITF. Todos los derechos reservados.</p>
        </div>
    </footer>

    <script>
        // Smooth scrolling for navigation links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });

        // Navbar background change on scroll
        window.addEventListener('scroll', function() {
            const navbar = document.getElementById('navbar');
            if (window.scrollY > 100) {
                navbar.style.background = 'rgba(26, 26, 46, 0.98)';
            } else {
                navbar.style.background = 'rgba(26, 26, 46, 0.95)';
            }
        });

        // Fade in animation on scroll
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver(function(entries) {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible');
                }
            });
        }, observerOptions);

        document.querySelectorAll('.fade-in').forEach(el => {
            observer.observe(el);
        });

        // Form submission handler
        document.querySelector('form').addEventListener('submit', function(e) {
            e.preventDefault();
            
            // Get form data
            const formData = new FormData(this);
            const data = Object.fromEntries(formData);
            
            // Create WhatsApp message
            const message = `¡Hola! Me interesa inscribirme en Taekwondo.13
            
Datos del alumno:
• Nombre: ${data.nombre}
• Edad: ${data.edad} años
• Clase: ${data.clase}
• Teléfono: ${data.telefono}

¡Espero su respuesta para coordinar la semana gratuita!`;
            
            // Open WhatsApp
            const whatsappUrl = `https://wa.me/5492216957529?text=${encodeURIComponent(message)}`;
            window.open(whatsappUrl, '_blank');
            
            // Reset form
            this.reset();
            
            // Show success message
            alert('¡Formulario enviado! Te redirigimos a WhatsApp para completar la inscripción.');
        });

        // Mobile menu toggle
        document.querySelector('.mobile-menu').addEventListener('click', function() {
            const navLinks = document.querySelector('.nav-links');
            navLinks.style.display = navLinks.style.display === 'flex' ? 'none' : 'flex';
        });
    </script>
</body>
</html>
