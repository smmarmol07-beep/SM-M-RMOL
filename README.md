<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SM MÁRMOL - Mantenimiento Profesional</title>
    <style>
        /* Estilos Generales */
        body {
            font-family: 'Helvetica Neue', Helvetica, Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #ffffff;
            color: #1a1a1a;
        }

        /* Colores: Negro (#000000), Blanco (#FFFFFF), Dorado (#D4AF37) */
        
        header {
            background-color: #000000;
            color: #D4AF37;
            padding: 40px 20px;
            text-align: center;
            border-bottom: 4px solid #D4AF37;
        }

        header h1 {
            margin: 0;
            font-size: 3em;
            letter-spacing: 8px;
            text-transform: uppercase;
        }

        header p {
            color: #ffffff;
            letter-spacing: 2px;
            margin-top: 10px;
        }

        .hero {
            background-color: #1a1a1a;
            color: #ffffff;
            padding: 60px 20px;
            text-align: center;
        }

        .hero h2 {
            color: #D4AF37;
            font-size: 2em;
        }

        .container {
            max-width: 1100px;
            margin: auto;
            padding: 40px 20px;
        }

        .section-title {
            text-align: center;
            text-transform: uppercase;
            border-bottom: 2px solid #D4AF37;
            padding-bottom: 10px;
            margin-bottom: 40px;
        }

        /* Servicios */
        .services {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
        }

        .service-card {
            border: 1px solid #e0e0e0;
            padding: 25px;
            text-align: center;
            transition: 0.3s;
            background: #fff;
        }

        .service-card:hover {
            border-color: #D4AF37;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }

        .service-card h3 {
            color: #000;
            margin-bottom: 15px;
        }

        /* Misión y Visión */
        .mv-section {
            background-color: #f9f9f9;
            padding: 60px 20px;
            margin-top: 40px;
        }

        .mv-container {
            display: flex;
            flex-wrap: wrap;
            gap: 40px;
            max-width: 1100px;
            margin: auto;
        }

        .mv-item {
            flex: 1;
            min-width: 300px;
        }

        .mv-item h3 {
            color: #D4AF37;
            font-size: 1.5em;
            text-transform: uppercase;
        }

        /* Botón WhatsApp */
        .btn-whatsapp {
            position: fixed;
            bottom: 30px;
            right: 30px;
            background-color: #25d366;
            color: white;
            padding: 15px 25px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: bold;
            box-shadow: 0 4px 12px rgba(0,0,0,0.2);
            z-index: 1000;
            display: flex;
            align-items: center;
        }

        footer {
            background-color: #000000;
            color: #ffffff;
            text-align: center;
            padding: 40px 20px;
            margin-top: 40px;
        }

        footer p {
            margin: 5px 0;
        }

        .gold-text {
            color: #D4AF37;
        }
    </style>
</head>
<body>

    <header>
        <h1>SM MÁRMOL</h1>
        <p>MANTENIMIENTO Y RESTAURACIÓN DE SUPERFICIES</p>
    </header>

    <section class="hero">
        <h2>Expertos en Brillo y Protección</h2>
        <p>Cuidado especializado para Mármol, Porcelanato, Quarztone, Pizarra, Piedra Muñeca y Granito.</p>
    </section>

    <div class="container">
        <h2 class="section-title">Nuestros Servicios</h2>
        <div class="services">
            <div class="service-card">
                <h3>Mesones</h3>
                <p>Mantenimiento y sellado profundo de mesones en cocina y baños. Trabajamos Quarztone y Granito.</p>
            </div>
            <div class="service-card">
                <h3>Pisos</h3>
                <p>Pulido, brillado y cristalizado de pisos en Mármol y Porcelanato para un acabado espejo.</p>
            </div>
            <div class="service-card">
                <h3>Piedras Especiales</h3>
                <p>Limpieza y mantenimiento técnico de Pizarra y Piedra Muñeca.</p>
            </div>
        </div>
    </div>

    <section class="mv-section">
        <div class="mv-container">
            <div class="mv-item">
                <h3>Misión</h3>
                <p>Brindar soluciones integrales de mantenimiento y restauración de superficies de alta gama, superando las expectativas de nuestros clientes a través de procesos técnicos de vanguardia y un compromiso inquebrantable con la calidad y la estética de sus espacios.</p>
            </div>
            <div class="mv-item">
                <h3>Visión</h3>
                <p>Para el año 2030, seremos la empresa líder en el sector de acabados y mantenimiento de piedras naturales y sintéticas a nivel regional, siendo reconocidos por nuestra excelencia operativa, el uso de materiales de primera y la transformación de espacios de lujo.</p>
            </div>
        </div>
    </section>

    <a href="https://wa.me/573181274959" class="btn-whatsapp" target="_blank">
        📲 Contactar por WhatsApp
    </a>

    <footer>
        <p class="gold-text">SM MÁRMOL &copy; 2026</p>
        <p>Teléfono: 318 127 4959</p>
        <p>Expertos en Mármol, Pizarra, Piedra Muñeca y más.</p>
    </footer>

</body>
