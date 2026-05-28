<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FLEX™ | Maximize Your Output</title>
    
    <!-- Preconnect y Preload para rendimiento optimizado -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link rel="preload" href="https://fonts.gstatic.com/s/bebasneue/v14/JTUSjIg1_i6t8kCHKm459Wlhyw.woff2" as="font" type="font/woff2" crossorigin>
    
    <link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    
    <script src="https://cdn.tailwindcss.com"></script>
    
    <style>
        :root {
            --bg: #020203;
            --bg-elevated: #08090d;
            --fg: #ffffff;
            --muted: #a0aec0;
            --accent-blue: #00A8FF;
            --accent-green: #00FF9D;
            --accent-red: #FF4D4D;
            --accent-glow-blue: rgba(0, 168, 255, 0.35);
            --accent-glow-green: rgba(0, 255, 157, 0.35);
            --card: #0b0c10;
            --border: #1e2130;
        }

        * { margin: 0; padding: 0; box-sizing: border-box; }
        html { scroll-behavior: smooth; }
        
        body {
            font-family: 'Inter', sans-serif;
            background: var(--bg);
            color: var(--fg);
            overflow-x: hidden;
            line-height: 1.6;
        }

        .font-display {
            font-family: 'Bebas Neue', sans-serif;
            letter-spacing: 0.05em;
        }

        /* Scrollbar */
        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: var(--bg); }
        ::-webkit-scrollbar-thumb { background: var(--accent-blue); border-radius: 4px; }

        /* Hero Background Effects */
        .hero-bg {
            position: absolute;
            inset: 0;
            overflow: hidden;
            z-index: 0;
        }

        .grid-pattern {
            position: absolute;
            inset: 0;
            background-image: 
                linear-gradient(rgba(0, 168, 255, 0.04) 1px, transparent 1px),
                linear-gradient(90deg, rgba(0, 168, 255, 0.04) 1px, transparent 1px);
            background-size: 60px 60px;
            will-change: transform;
            animation: gridMove 20s linear infinite;
        }

        @keyframes gridMove {
            0% { transform: translate(0, 0); }
            100% { transform: translate(60px, 60px); }
        }

        .glow-orb {
            position: absolute;
            border-radius: 50%;
            filter: blur(120px);
            opacity: 0.4;
            will-change: transform;
            animation: orbFloat 10s ease-in-out infinite;
        }

        .orb-1 {
            width: 500px;
            height: 500px;
            background: var(--accent-blue);
            top: -150px;
            right: -100px;
        }

        .orb-2 {
            width: 400px;
            height: 400px;
            background: var(--accent-green);
            bottom: -100px;
            left: -100px;
            opacity: 0.25;
        }

        @keyframes orbFloat {
            0%, 100% { transform: translate(0, 0) scale(1); }
            50% { transform: translate(40px, -40px) scale(1.1); }
        }

        #particleCanvas {
            position: absolute;
            inset: 0;
            z-index: 1;
            pointer-events: none;
        }

        /* Navigation */
        .nav-blur {
            backdrop-filter: blur(20px);
            background: rgba(2, 2, 3, 0.85);
            border-bottom: 1px solid var(--border);
        }

        .nav-link {
            position: relative;
            color: var(--muted);
            transition: color 0.3s ease;
        }

        .nav-link::after {
            content: '';
            position: absolute;
            bottom: -4px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--accent-blue);
            transition: width 0.3s ease;
        }

        .nav-link:hover { color: var(--fg); }
        .nav-link:hover::after { width: 100%; }

        /* Hero Content */
        .hero-content { position: relative; z-index: 10; }

        .hero-title {
            font-size: clamp(3rem, 12vw, 10rem);
            line-height: 0.9;
            text-transform: uppercase;
        }

        .hero-title span {
            display: inline-block;
            background: linear-gradient(135deg, var(--fg) 0%, var(--accent-blue) 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .hero-tagline {
            font-size: clamp(1rem, 3vw, 1.5rem);
            color: var(--accent-green);
            letter-spacing: 0.3em;
            text-transform: uppercase;
        }

        /* Buttons */
        .btn-primary {
            position: relative;
            display: inline-flex;
            align-items: center;
            gap: 12px;
            padding: 16px 40px;
            background: var(--accent-green);
            color: var(--bg);
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 0.1em;
            border: none;
            cursor: pointer;
            overflow: hidden;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 20px 40px var(--accent-glow-green);
        }

        .btn-secondary {
            display: inline-flex;
            align-items: center;
            gap: 12px;
            padding: 16px 40px;
            background: transparent;
            color: var(--accent-blue);
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 0.1em;
            border: 2px solid var(--accent-blue);
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .btn-secondary:hover {
            background: rgba(0, 168, 255, 0.1);
            border-color: var(--fg);
            color: var(--fg);
        }

        /* Stats */
        .stat-number {
            font-size: clamp(2.5rem, 6vw, 4rem);
            background: linear-gradient(135deg, var(--accent-blue) 0%, var(--accent-green) 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        /* Cards */
        .product-card {
            position: relative;
            background: var(--card);
            border: 1px solid var(--border);
            padding: 40px;
            transition: all 0.4s ease;
            overflow: hidden;
        }

        .product-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 3px;
            background: linear-gradient(90deg, transparent, var(--accent-blue), transparent);
            transform: translateX(-100%);
            transition: transform 0.5s ease;
        }

        .product-card:hover {
            transform: translateY(-8px);
            border-color: var(--accent-blue);
            box-shadow: 0 30px 60px rgba(0, 0, 0, 0.6);
        }

        .product-card:hover::before { transform: translateX(0); }

        .tech-badge {
            display: inline-block;
            padding: 6px 16px;
            background: rgba(0, 168, 255, 0.1);
            border: 1px solid rgba(0, 168, 255, 0.3);
            color: var(--accent-blue);
            font-size: 0.75rem;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 0.1em;
        }

        .team-card {
            background: var(--card);
            border: 1px solid var(--border);
            padding: 32px;
            text-align: center;
            transition: all 0.3s ease;
        }

        .team-card:hover {
            border-color: var(--accent-blue);
            transform: scale(1.02);
        }

        .team-avatar {
            width: 80px;
            height: 80px;
            background: linear-gradient(135deg, var(--accent-blue) 0%, #0056b3 100%);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 20px;
            font-family: 'Bebas Neue', sans-serif;
            font-size: 1.5rem;
            color: var(--bg);
        }

        /* Reveal Animation */
        .reveal {
            opacity: 0;
            transform: translateY(40px);
            transition: all 0.8s cubic-bezier(0.16, 1, 0.3, 1);
        }
        .reveal.active { opacity: 1; transform: translateY(0); }
        .reveal-delay-1 { transition-delay: 0.1s; }
        .reveal-delay-2 { transition-delay: 0.2s; }
        .reveal-delay-3 { transition-delay: 0.3s; }
        .reveal-delay-4 { transition-delay: 0.4s; }
        .reveal-delay-5 { transition-delay: 0.5s; }

        .feature-icon {
            width: 60px;
            height: 60px;
            background: linear-gradient(135deg, rgba(0, 168, 255, 0.1) 0%, rgba(0, 168, 255, 0.05) 100%);
            border: 1px solid rgba(0, 168, 255, 0.2);
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 20px;
        }
        .feature-icon svg { width: 28px; height: 28px; stroke: var(--accent-blue); }

        .guarantee-badge {
            display: inline-flex;
            align-items: center;
            gap: 8px;
            padding: 12px 24px;
            background: rgba(0, 255, 157, 0.1);
            border: 1px solid rgba(0, 255, 157, 0.3);
            color: var(--accent-green);
            font-weight: 600;
            font-size: 0.875rem;
        }

        /* Floating Buttons System */
        .floating-buttons {
            position: fixed;
            bottom: 30px;
            right: 30px;
            display: flex;
            flex-direction: column;
            gap: 15px;
            z-index: 999;
        }

        .float-btn {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 4px 15px rgba(0,0,0,0.3);
            transition: transform 0.3s ease, box-shadow 0.3s ease;
            text-decoration: none;
        }

        .float-btn:hover {
            transform: scale(1.1) translateY(-3px);
        }

        .float-btn svg {
            width: 28px;
            height: 28px;
        }

        /* WhatsApp Button Styling */
        .float-wa {
            background: #25D366;
        }
        .float-wa svg {
            fill: #fff;
        }
        .float-wa:hover {
            box-shadow: 0 6px 20px rgba(37, 211, 102, 0.5);
        }

        /* Instagram Button Styling */
        .float-ig {
            background: radial-gradient(circle at 30% 107%, #fdf497 0%, #fdf497 5%, #fd5949 45%, #d6249f 60%, #285AEB 90%);
        }
        .float-ig svg {
            fill: #fff;
        }
        .float-ig:hover {
            box-shadow: 0 6px 20px rgba(214, 36, 159, 0.5);
        }

        footer {
            background: var(--bg-elevated);
            border-top: 1px solid var(--border);
        }

        @media (max-width: 768px) {
            .floating-buttons {
                bottom: 20px;
                right: 20px;
            }
            .float-btn {
                width: 55px;
                height: 55px;
            }
        }

        @media (prefers-reduced-motion: reduce) {
            *, *::before, *::after {
                animation-duration: 0.01ms !important;
                animation-iteration-count: 1 !important;
                transition-duration: 0.01ms !important;
            }
        }

        /* Mobile Menu */
        .mobile-menu {
            position: fixed;
            inset: 0;
            background: rgba(2, 2, 3, 0.98);
            z-index: 100;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            gap: 32px;
            transform: translateX(100%);
            transition: transform 0.4s ease;
        }
        .mobile-menu.open { transform: translateX(0); }
        .mobile-menu a {
            font-family: 'Bebas Neue', sans-serif;
            font-size: 2rem;
            color: var(--fg);
            text-decoration: none;
            transition: color 0.3s ease;
        }
        .mobile-menu a:hover { color: var(--accent-blue); }

        .price-tag {
            font-family: 'Bebas Neue', sans-serif;
            font-size: 2.5rem;
            color: var(--accent-green);
        }
        .price-original {
            font-size: 1.25rem;
            color: var(--muted);
            text-decoration: line-through;
        }
    </style>
</head>
<body>

    <!-- Floating Buttons (WA & IG) -->
    <div class="floating-buttons">
        <!-- Instagram Button -->
        <a href="https://www.instagram.com/official_fl3x?igsh=cmtpbXBodDhobDVh&utm_source=ig_contact_invite" target="_blank" class="float-btn float-ig" aria-label="Instagram">
            <svg viewBox="0 0 24 24">
                <path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/>
            </svg>
        </a>
        <!-- WhatsApp Button -->
        <a href="https://wa.me/573103606774" target="_blank" class="float-btn float-wa" aria-label="WhatsApp">
            <svg viewBox="0 0 24 24">
                <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
            </svg>
        </a>
    </div>

    <!-- Navigation -->
    <nav class="nav-blur fixed top-0 left-0 right-0 z-50">
        <div class="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between">
            <a href="#" class="font-display text-3xl tracking-wider text-white">FLEX</a>
            <div class="hidden md:flex items-center gap-8">
                <a href="#about" class="nav-link text-sm font-medium uppercase tracking-wider">Nosotros</a>
                <a href="#products" class="nav-link text-sm font-medium uppercase tracking-wider">Productos</a>
                <a href="#technology" class="nav-link text-sm font-medium uppercase tracking-wider">Tecnologia</a>
            </div>
            <button id="menuToggle" class="md:hidden w-10 h-10 flex flex-col items-center justify-center gap-1.5" aria-label="Menu">
                <span class="w-6 h-0.5 bg-white transition-all duration-300"></span>
                <span class="w-6 h-0.5 bg-white transition-all duration-300"></span>
                <span class="w-6 h-0.5 bg-white transition-all duration-300"></span>
            </button>
        </div>
    </nav>

    <!-- Mobile Menu -->
    <div id="mobileMenu" class="mobile-menu">
        <button id="closeMenu" class="absolute top-6 right-6 w-10 h-10 flex items-center justify-center" aria-label="Cerrar menu">
            <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <line x1="18" y1="6" x2="6" y2="18"></line>
                <line x1="6" y1="6" x2="18" y2="18"></line>
            </svg>
        </button>
        <a href="#about" class="mobile-link">Nosotros</a>
        <a href="#products" class="mobile-link">Productos</a>
        <a href="#technology" class="mobile-link">Tecnologia</a>
    </div>

    <!-- Hero Section -->
    <section class="relative min-h-screen flex items-center">
        <div class="hero-bg">
            <div class="grid-pattern"></div>
            <div class="glow-orb orb-1"></div>
            <div class="glow-orb orb-2"></div>
            <canvas id="particleCanvas"></canvas>
        </div>

        <div class="hero-content max-w-7xl mx-auto px-6 pt-32 pb-20">
            <div class="max-w-4xl">
                <p class="hero-tagline font-display mb-4 reveal">Maximize your output, Minimize your risk</p>
                <h1 class="hero-title font-display reveal reveal-delay-1">
                    <span>FLEX</span>-<br>BOOST
                </h1>
                <p class="text-xl md:text-2xl text-gray-400 mt-6 mb-8 max-w-2xl reveal reveal-delay-2">
                    El calcetin hibrido de alto rendimiento que transforma tu energia en potencia pura. Tecnologia de bio-ingenieria textil creada en Colombia para futbolistas reales.
                </p>
                <div class="flex flex-wrap gap-4 reveal reveal-delay-3">
                    <button class="btn-primary">
                        <span>Comprar Ahora</span>
                        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                            <line x1="5" y1="12" x2="19" y2="12"></line>
                            <polyline points="12 5 19 12 12 19"></polyline>
                        </svg>
                    </button>
                    <button class="btn-secondary">
                        <span>Ver Tecnologia</span>
                    </button>
                </div>
            </div>

            <!-- Stats -->
            <div class="grid grid-cols-2 md:grid-cols-4 gap-8 mt-20 pt-20 border-t border-gray-800">
                <div class="reveal reveal-delay-1">
                    <p class="stat-number font-display">90</p>
                    <p class="text-sm text-gray-500 uppercase tracking-wider">Dias de garantia</p>
                </div>
                <div class="reveal reveal-delay-2">
                    <p class="stat-number font-display">3x</p>
                    <p class="text-sm text-gray-500 uppercase tracking-wider">Mayor estabilidad</p>
                </div>
                <div class="reveal reveal-delay-3">
                    <p class="stat-number font-display">100%</p>
                    <p class="text-sm text-gray-500 uppercase tracking-wider">Colombiano</p>
                </div>
                <div class="reveal reveal-delay-4">
                    <p class="stat-number font-display">0</p>
                    <p class="text-sm text-gray-500 uppercase tracking-wider">Deslizamientos</p>
                </div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-32 relative">
        <div class="max-w-7xl mx-auto px-6">
            <div class="grid lg:grid-cols-2 gap-16 items-center">
                <div>
                    <p class="text-sm font-medium uppercase tracking-wider mb-4 reveal" style="color: var(--accent-blue)">Sobre Nosotros</p>
                    <h2 class="font-display text-5xl md:text-6xl mb-6 reveal reveal-delay-1">
                        NO VENDEMOS ROPA,<br>
                        <span style="color: var(--accent-blue)">VENDEMOS VENTAJA COMPETITIVA</span>
                    </h2>
                    <p class="text-gray-400 text-lg mb-8 reveal reveal-delay-2">
                        FLEX es una compania de bio-ingenieria textil enfocada en el futbol de alto rendimiento. Desarrollamos equipamiento tecnico que utiliza la fisica del cuerpo para potenciar la fuerza y proteger la integridad del atleta.
                    </p>
                    <div class="guarantee-badge reveal reveal-delay-3">
                        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                            <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"></path>
                            <polyline points="9 12 11 14 15 10"></polyline>
                        </svg>
                        <span>90 dias de garantia real</span>
                    </div>
                </div>

                <div>
                    <p class="text-sm font-medium text-gray-500 uppercase tracking-wider mb-6 reveal">Equipo Fundador</p>
                    <div class="grid grid-cols-2 gap-4">
                        <div class="team-card reveal reveal-delay-1">
                            <div class="team-avatar">JR</div>
                            <p class="font-semibold">Juan Ramirez</p>
                            <p class="text-sm text-gray-500">Co-Fundador</p>
                        </div>
                        <div class="team-card reveal reveal-delay-2">
                            <div class="team-avatar">JC</div>
                            <p class="font-semibold">Juan Esteban Castro</p>
                            <p class="text-sm text-gray-500">Co-Fundador</p>
                        </div>
                        <div class="team-card reveal reveal-delay-3">
                            <div class="team-avatar">JR</div>
                            <p class="font-semibold">Jeronimo Roncancio</p>
                            <p class="text-sm text-gray-500">Co-Fundador</p>
                        </div>
                        <div class="team-card reveal reveal-delay-4">
                            <div class="team-avatar">DC</div>
                            <p class="font-semibold">Diego Cubides</p>
                            <p class="text-sm text-gray-500">Co-Fundador</p>
                        </div>
                        <div class="team-card reveal reveal-delay-5 col-span-2 max-w-xs mx-auto">
                            <div class="team-avatar">AR</div>
                            <p class="font-semibold">Andres Rincon</p>
                            <p class="text-sm text-gray-500">Co-Fundador</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Products Section -->
    <section id="products" class="py-32 relative bg-gradient-to-b from-transparent via-[#050508] to-transparent">
        <div class="max-w-7xl mx-auto px-6">
            <div class="text-center mb-16">
                <p class="text-sm font-medium uppercase tracking-wider mb-4 reveal" style="color: var(--accent-blue)">Producto Insignia</p>
                <h2 class="font-display text-5xl md:text-7xl reveal reveal-delay-1">FLEX-BOOST</h2>
                <p class="text-gray-400 text-lg mt-4 max-w-2xl mx-auto reveal reveal-delay-2">
                    El calcetin de rendimiento hibrido que te da el impulso adicional en cada arranque y cada salto.
                </p>
            </div>

            <div class="grid lg:grid-cols-3 gap-8">
                <!-- Product Card -->
                <div class="product-card lg:col-span-2 reveal">
                    <div class="flex flex-wrap gap-3 mb-6">
                        <span class="tech-badge">Compresion Dinamica</span>
                        <span class="tech-badge">Grip Reactivo</span>
                        <span class="tech-badge">Aero-DryFabric</span>
                    </div>
                    <h3 class="font-display text-3xl mb-4">FLEX-BOOST PRO</h3>
                    <p class="text-gray-400 mb-6">
                        Nuestro producto estrella. Combina estabilizacion de ligamentos, puntos de traccion de silicona industrial y fibras colombianas de secado ultra rapido. Diseñado para futbolistas que entrenan 3+ veces por semana.
                    </p>
                    <ul class="space-y-3 mb-8">
                        <li class="flex items-center gap-3 text-gray-300">
                            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="var(--accent-green)" stroke-width="2">
                                <polyline points="20 6 9 17 4 12"></polyline>
                            </svg>
                            Efecto Zero-Slip garantizado
                        </li>
                        <li class="flex items-center gap-3 text-gray-300">
                            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="var(--accent-green)" stroke-width="2">
                                <polyline points="20 6 9 17 4 12"></polyline>
                            </svg>
                            Soporte biomecanico tipo vendaje
                        </li>
                        <li class="flex items-center gap-3 text-gray-300">
                            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="var(--accent-green)" stroke-width="2">
                                <polyline points="20 6 9 17 4 12"></polyline>
                            </svg>
                            Tecnologia local de elite
                        </li>
                    </ul>
                    <div class="flex items-end gap-4">
                        <span class="price-tag">$35.000 COP</span>
                        <span class="price-original">$130.000</span>
                    </div>
                </div>

                <!-- Side Info -->
                <div class="space-y-4">
                    <div class="product-card reveal reveal-delay-1">
                        <h4 class="font-display text-xl mb-2">Garantia 90 Dias</h4>
                        <p class="text-sm text-gray-400">Si el grip pierde adherencia o la compresion se deforma, cambio inmediato sin preguntas.</p>
                    </div>
                    <div class="product-card reveal reveal-delay-2">
                        <h4 class="font-display text-xl mb-2">Envio Nacional</h4>
                        <p class="text-sm text-gray-400">Envios a todo Colombia desde nuestra sede en Bogota. Entrega en 2-5 dias habiles.</p>
                    </div>
                    <div class="product-card reveal reveal-delay-3">
                        <h4 class="font-display text-xl mb-2">Produccion Local</h4>
                        <p class="text-sm text-gray-400">100% fabricado en Colombia con materiales de nivel internacional.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Technology Section -->
    <section id="technology" class="py-32 relative">
        <div class="max-w-7xl mx-auto px-6">
            <div class="text-center mb-16">
                <p class="text-sm font-medium uppercase tracking-wider mb-4 reveal" style="color: var(--accent-blue)">Tecnologia Patentada</p>
                <h2 class="font-display text-5xl md:text-6xl reveal reveal-delay-1">
                    POR QUE SOMOS<br><span style="color: var(--accent-green)">DIFERENTES</span>
                </h2>
            </div>

            <div class="grid md:grid-cols-3 gap-8">
                <div class="reveal reveal-delay-1">
                    <div class="feature-icon">
                        <svg viewBox="0 0 24 24" fill="none" stroke-width="1.5">
                            <circle cx="12" cy="12" r="10"></circle>
                            <path d="M12 6v6l4 2"></path>
                        </svg>
                    </div>
                    <h3 class="font-display text-2xl mb-3">Efecto Zero-Slip</h3>
                    <p class="text-gray-400">
                        Mientras otros calcetines tienen gomitas esteticas, los nuestros usan silicona de grado tecnico que genera friccion mecanica real. Cero deslizamientos dentro de la bota.
                    </p>
                </div>

                <div class="reveal reveal-delay-2">
                    <div class="feature-icon">
                        <svg viewBox="0 0 24 24" fill="none" stroke-width="1.5">
                            <path d="M12 22c5.523 0 10-4.477 10-10S17.523 2 12 2 2 6.477 2 12s4.477 10 10 10z"></path>
                            <path d="M12 18a6 6 0 1 0 0-12 6 6 0 0 0 0 12z"></path>
                            <circle cx="12" cy="12" r="2"></circle>
                        </svg>
                    </div>
                    <h3 class="font-display text-2xl mb-3">Soporte Biomecanico</h3>
                    <p class="text-gray-400">
                        El diseño del tejido en el tobillo imita el vendaje funcional de un fisioterapeuta. Estabiliza los ligamentos sin restringir el flujo sanguineo.
                    </p>
                </div>

                <div class="reveal reveal-delay-3">
                    <div class="feature-icon">
                        <svg viewBox="0 0 24 24" fill="none" stroke-width="1.5">
                            <path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z"></path>
                        </svg>
                    </div>
                    <h3 class="font-display text-2xl mb-3">Tecnologia Local de Elite</h3>
                    <p class="text-gray-400">
                        Aprovechamos la potencia textil de Colombia para ofrecer materiales de nivel internacional sin los costos excesivos de importacion.
                    </p>
                </div>
            </div>

            <!-- Comparison Table (Fixed Colors) -->
            <div class="mt-20 p-8 bg-[#0d0f14] border border-gray-700 rounded-lg reveal">
                <h3 class="font-display text-2xl mb-6 text-center text-white">Comparativa FLEX vs Competencia</h3>
                <div class="overflow-x-auto">
                    <table class="w-full text-left text-white">
                        <thead>
                            <tr class="border-b border-gray-600">
                                <th class="py-4 pr-4 font-medium text-gray-300">Caracteristica</th>
                                <th class="py-4 px-4 font-display text-xl" style="color: var(--accent-blue)">FLEX-BOOST</th>
                                <th class="py-4 px-4 text-gray-300">Marcas Genericas</th>
                                <th class="py-4 pl-4 text-gray-300">Marcas Elite Import.</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr class="border-b border-gray-700">
                                <td class="py-4 pr-4 font-medium">Silicona tecnica real</td>
                                <td class="py-4 px-4 font-semibold" style="color: var(--accent-green)">Si</td>
                                <td class="py-4 px-4 text-gray-400">Gomitas decorativas</td>
                                <td class="py-4 pl-4 font-semibold" style="color: var(--accent-green)">Si</td>
                            </tr>
                            <tr class="border-b border-gray-700">
                                <td class="py-4 pr-4 font-medium">Soporte biomecanico</td>
                                <td class="py-4 px-4 font-semibold" style="color: var(--accent-green)">Si</td>
                                <td class="py-4 px-4 font-semibold" style="color: var(--accent-red)">No</td>
                                <td class="py-4 pl-4 text-gray-400">Limitado</td>
                            </tr>
                            <tr class="border-b border-gray-700">
                                <td class="py-4 pr-4 font-medium">Garantia real</td>
                                <td class="py-4 px-4 font-semibold" style="color: var(--accent-green)">90 dias</td>
                                <td class="py-4 px-4 font-semibold" style="color: var(--accent-red)">No tiene</td>
                                <td class="py-4 pl-4 text-gray-400">30 dias</td>
                            </tr>
                            <tr>
                                <td class="py-4 pr-4 font-medium">Precio accesible</td>
                                <td class="py-4 px-4 font-bold text-lg" style="color: var(--accent-green)">$35.000</td>
                                <td class="py-4 px-4 text-gray-400">$25.000</td>
                                <td class="py-4 pl-4 text-gray-400">$150.000+</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="py-12">
        <div class="max-w-7xl mx-auto px-6">
            <div class="flex flex-col md:flex-row items-center justify-between gap-6">
                <div class="flex items-center gap-8">
                    <span class="font-display text-2xl">FLEX</span>
                    <p class="text-sm text-gray-500">Maximize your output, Minimize your risk</p>
                </div>
                <div class="flex items-center gap-6">
                    <a href="https://www.instagram.com/official_fl3x?igsh=cmtpbXBodDhobDVh&utm_source=ig_contact_invite" target="_blank" class="text-gray-500 hover:text-white transition-colors" aria-label="Instagram">
                        <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
                            <rect x="2" y="2" width="20" height="20" rx="5" ry="5"></rect>
                            <path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"></path>
                            <line x1="17.5" y1="6.5" x2="17.51" y2="6.5"></line>
                        </svg>
                    </a>
                    <a href="https://wa.me/573103606774" target="_blank" class="text-gray-500 hover:text-white transition-colors" aria-label="WhatsApp">
                        <svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor">
                            <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
                        </svg>
                    </a>
                </div>
            </div>
            <div class="mt-8 pt-8 border-t border-gray-800 text-center">
                <p class="text-sm text-gray-600">2024 FLEX. Todos los derechos reservados. Hecho en Colombia.</p>
            </div>
        </div>
    </footer>

    <script>
        // Variables globales inicializadas
        const menuToggle = document.getElementById('menuToggle');
        const mobileMenu = document.getElementById('mobileMenu');
        const closeMenu = document.getElementById('closeMenu');
        const mobileLinks = document.querySelectorAll('.mobile-link');
        const canvas = document.getElementById('particleCanvas');
        const ctx = canvas.getContext('2d');
        const nav = document.querySelector('nav');
        
        let particles = [];
        let animationId = null;
        let mouseX = 0;
        let mouseY = 0;
        
        const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
        const isMobile = window.innerWidth < 768;

        // --- Menu Functions ---
        function toggleMobileMenu() { mobileMenu.classList.toggle('open'); }
        function closeMobileMenuFn() { mobileMenu.classList.remove('open'); }

        menuToggle.addEventListener('click', toggleMobileMenu);
        closeMenu.addEventListener('click', closeMobileMenuFn);
        mobileLinks.forEach(link => link.addEventListener('click', closeMobileMenuFn));

        // --- Particle System (Optimized) ---
        function resizeCanvas() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
        }

        class Particle {
            constructor() { this.reset(); }
            reset() {
                this.x = Math.random() * canvas.width;
                this.y = Math.random() * canvas.height;
                this.size = Math.random() * 2 + 0.5;
                this.speedX = (Math.random() - 0.5) * 0.5;
                this.speedY = (Math.random() - 0.5) * 0.5;
                this.opacity = Math.random() * 0.5 + 0.1;
                this.color = Math.random() > 0.5 ? '0, 168, 255' : '0, 255, 157';
            }
            update() {
                this.x += this.speedX;
                this.y += this.speedY;
                if (mouseX && mouseY) {
                    const dx = mouseX - this.x;
                    const dy = mouseY - this.y;
                    const distance = Math.sqrt(dx * dx + dy * dy);
                    if (distance < 100) {
                        const force = (100 - distance) / 100;
                        this.x -= dx * force * 0.02;
                        this.y -= dy * force * 0.02;
                    }
                }
                if (this.x < 0) this.x = canvas.width;
                if (this.x > canvas.width) this.x = 0;
                if (this.y < 0) this.y = canvas.height;
                if (this.y > canvas.height) this.y = 0;
            }
            draw() {
                ctx.beginPath();
                ctx.arc(this.x, this.y, Math.max(0.1, this.size), 0, Math.PI * 2);
                ctx.fillStyle = `rgba(${this.color}, ${this.opacity})`;
                ctx.fill();
            }
        }

        function initParticles() {
            particles = [];
            const count = prefersReducedMotion ? 0 : (isMobile ? 25 : 50);
            for (let i = 0; i < count; i++) particles.push(new Particle());
        }

        function animateParticles() {
            if (prefersReducedMotion) return;
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            particles.forEach(p => { p.update(); p.draw(); });
            if (!isMobile && particles.length < 60) {
                particles.forEach((p1, i) => {
                    particles.slice(i + 1).forEach(p2 => {
                        const dx = p1.x - p2.x;
                        const dy = p1.y - p2.y;
                        const distSq = dx * dx + dy * dy;
                        if (distSq < 14400) {
                            ctx.beginPath();
                            ctx.moveTo(p1.x, p1.y);
                            ctx.lineTo(p2.x, p2.y);
                            ctx.strokeStyle = `rgba(0, 168, 255, ${0.08 * (1 - distSq / 14400)})`;
                            ctx.lineWidth = 0.5;
                            ctx.stroke();
                        }
                    });
                });
            }
            animationId = requestAnimationFrame(animateParticles);
        }

        // --- Scroll Reveal ---
        function setupScrollReveal() {
            const revealElements = document.querySelectorAll('.reveal');
            const observer = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) entry.target.classList.add('active');
                });
            }, { threshold: 0.1, rootMargin: '0px 0px -50px 0px' });
            revealElements.forEach(el => observer.observe(el));
        }

        // --- Smooth Scroll ---
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) target.scrollIntoView({ behavior: 'smooth', block: 'start' });
            });
        });

        // --- Nav Scroll Effect ---
        window.addEventListener('scroll', () => {
            if (window.scrollY > 50) nav.style.background = 'rgba(2, 2, 3, 0.95)';
            else nav.style.background = 'rgba(2, 2, 3, 0.85)';
        });

        // --- Mouse Tracking (Throttled) ---
        let ticking = false;
        document.addEventListener('mousemove', (e) => {
            if (!ticking) {
                window.requestAnimationFrame(() => {
                    mouseX = e.clientX;
                    mouseY = e.clientY;
                    ticking = false;
                });
                ticking = true;
            }
        });

        // --- Init ---
        function init() {
            resizeCanvas();
            initParticles();
            animateParticles();
            setupScrollReveal();
        }

        window.addEventListener('resize', () => { resizeCanvas(); initParticles(); });
        init();
    </script>
</body>
</html>
