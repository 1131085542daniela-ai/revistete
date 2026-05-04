<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ReVístete - Pasto Circular</title>
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --green-primary: #2E7D32;
            --green-light: #A5D6A7;
            --bg-light: #F9F9F9;
            --text-dark: #333333;
            --white: #ffffff;
            --spacing: 8px;
        }

        body {
            font-family: 'Poppins', sans-serif;
            background-color: var(--bg-light);
            color: var(--text-dark);
            line-height: 1.6;
        }

        .container {
            max-width: 480px;
            margin: 0 auto;
            background: var(--white);
            min-height: 100vh;
            padding-bottom: 80px;
        }

        /* PANTALLA DE BIENVENIDA */
        #welcome-screen {
            padding: 40px 24px;
            text-align: center;
        }

        .welcome-title {
            font-size: 32px;
            font-weight: 700;
            color: var(--green-primary);
            margin-bottom: 16px;
        }

        .welcome-subtitle {
            font-size: 16px;
            color: var(--text-dark);
            margin-bottom: 40px;
            line-height: 1.8;
        }

        /* FORMULARIO DE REGISTRO */
        .form-group {
            margin-bottom: 24px;
        }

        label {
            display: block;
            font-size: 14px;
            font-weight: 600;
            color: var(--text-dark);
            margin-bottom: 8px;
        }

        input, select {
            width: 100%;
            padding: 12px 16px;
            border: 2px solid #e0e0e0;
            border-radius: 12px;
            font-size: 14px;
            font-family: 'Poppins', sans-serif;
            transition: all 0.3s ease;
        }

        input:focus, select:focus {
            outline: none;
            border-color: var(--green-primary);
            box-shadow: 0 0 0 3px rgba(46, 125, 50, 0.1);
        }

        /* BOTONES */
        .btn {
            width: 100%;
            padding: 14px 24px;
            font-size: 16px;
            font-weight: 600;
            border: none;
            border-radius: 12px;
            cursor: pointer;
            transition: all 0.3s ease;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }

        .btn-primary {
            background-color: var(--green-primary);
            color: var(--white);
        }

        .btn-primary:hover {
            background-color: #1b5e20;
            transform: translateY(-2px);
            box-shadow: 0 8px 16px rgba(46, 125, 50, 0.3);
        }

        .btn-secondary {
            background-color: var(--green-light);
            color: var(--green-primary);
        }

        .btn-secondary:hover {
            background-color: #81c784;
            transform: translateY(-2px);
        }

        .btn-small {
            padding: 10px 16px;
            font-size: 14px;
            width: auto;
        }

        /* MODAL */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.5);
            backdrop-filter: blur(4px);
            z-index: 1000;
            align-items: center;
            justify-content: center;
        }

        .modal.active {
            display: flex;
        }

        .modal-content {
            background: var(--white);
            padding: 40px 24px;
            border-radius: 20px;
            max-width: 90%;
            max-height: 90vh;
            overflow-y: auto;
            animation: slideUp 0.3s ease;
        }

        @keyframes slideUp {
            from {
                transform: translateY(50px);
                opacity: 0;
            }
            to {
                transform: translateY(0);
                opacity: 1;
            }
        }

        .modal-title {
            font-size: 28px;
            font-weight: 700;
            color: var(--green-primary);
            margin-bottom: 16px;
        }

        .modal-text {
            font-size: 14px;
            line-height: 1.8;
            color: var(--text-dark);
            margin-bottom: 24px;
        }

        .checkbox-group {
            display: flex;
            align-items: center;
            margin: 24px 0;
            padding: 16px;
            background: var(--bg-light);
            border-radius: 12px;
        }

        .checkbox-group input[type="checkbox"] {
            width: 24px;
            height: 24px;
            margin-right: 12px;
            cursor: pointer;
            accent-color: var(--green-primary);
        }

        .checkbox-group label {
            margin-bottom: 0;
            font-weight: 500;
        }

        /* DASHBOARD */
        #dashboard {
            display: none;
            padding: 24px;
        }

        .header {
            margin-bottom: 32px;
        }

        .header h1 {
            font-size: 28px;
            font-weight: 700;
            color: var(--green-primary);
            margin-bottom: 8px;
        }

        .header p {
            font-size: 14px;
            color: #666;
        }

        /* MEDIDOR DE IMPACTO */
        .impact-meter {
            background: linear-gradient(135deg, var(--green-light), var(--green-primary));
            padding: 32px;
            border-radius: 20px;
            text-align: center;
            margin-bottom: 32px;
            box-shadow: 0 8px 24px rgba(46, 125, 50, 0.2);
            color: var(--white);
        }

        .impact-label {
            font-size: 12px;
            text-transform: uppercase;
            letter-spacing: 1px;
            opacity: 0.9;
            margin-bottom: 8px;
        }

        #impact-counter {
            font-size: 64px;
            font-weight: 700;
            margin-bottom: 16px;
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.05); }
        }

        .impact-details {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 16px;
            margin-top: 16px;
        }

        .impact-stat {
            background: rgba(255, 255, 255, 0.2);
            padding: 12px;
            border-radius: 12px;
        }

        .impact-stat-value {
            font-size: 18px;
            font-weight: 700;
        }

        .impact-stat-label {
            font-size: 11px;
            opacity: 0.8;
        }

        /* GRID DE ACCIONES */
        .actions-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 16px;
            margin-bottom: 24px;
        }

        .action-card {
            background: var(--white);
            border: 2px solid #e0e0e0;
            padding: 24px 16px;
            border-radius: 16px;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .action-card:hover {
            transform: translateY(-8px);
            border-color: var(--green-primary);
            box-shadow: 0 12px 24px rgba(46, 125, 50, 0.15);
            background: var(--bg-light);
        }

        .action-icon {
            font-size: 36px;
            margin-bottom: 8px;
        }

        .action-title {
            font-size: 14px;
            font-weight: 600;
            color: var(--text-dark);
        }

        .action-card.full-width {
            grid-column: 1 / -1;
        }

        /* NAVEGACIÓN INFERIOR */
        .bottom-nav {
            position: fixed;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 100%;
            max-width: 480px;
            background: var(--white);
            border-top: 2px solid #e0e0e0;
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 0;
            padding: 8px 0;
        }

        .nav-icon {
            padding: 12px 8px;
            text-align: center;
            cursor: pointer;
            font-size: 24px;
            transition: all 0.3s ease;
            background: none;
            border: none;
        }

        .nav-icon:hover {
            background: var(--bg-light);
        }

        /* SECCIONES */
        .section {
            display: none;
            padding: 24px;
        }

        .section.active {
            display: block;
            animation: fadeIn 0.3s ease;
        }

        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }

        .section-title {
            font-size: 28px;
            font-weight: 700;
            color: var(--green-primary);
            margin-bottom: 24px;
        }

        .section-subtitle {
            font-size: 20px;
            font-weight: 600;
            color: var(--text-dark);
            margin: 24px 0 16px 0;
        }

        /* MI PRENDA */
        .prenda-card {
            background: var(--bg-light);
            padding: 24px;
            border-radius: 16px;
            margin-bottom: 16px;
        }

        .prenda-info {
            font-size: 14px;
            margin-bottom: 8px;
        }

        .prenda-info strong {
            color: var(--green-primary);
        }

        /* CUIDADOS */
        .care-item {
            background: var(--bg-light);
            padding: 16px;
            border-radius: 12px;
            margin-bottom: 12px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .care-item:hover {
            background: var(--green-light);
            transform: translateX(4px);
        }

        .care-icon {
            font-size: 24px;
            margin-right: 16px;
        }

        .care-text {
            flex: 1;
        }

        .care-text h3 {
            font-size: 14px;
            font-weight: 600;
            color: var(--text-dark);
        }

        .care-text p {
            font-size: 12px;
            color: #666;
            margin-top: 4px;
        }

        .care-check {
            font-size: 24px;
            color: var(--green-primary);
        }

        /* MAPA */
        #map {
            width: 100%;
            height: 400px;
            border-radius: 16px;
            margin-bottom: 16px;
        }

        .location-card {
            background: var(--bg-light);
            padding: 16px;
            border-radius: 12px;
            margin-bottom: 12px;
            border-left: 4px solid var(--green-primary);
        }

        .location-name {
            font-size: 14px;
            font-weight: 600;
            color: var(--text-dark);
            margin-bottom: 4px;
        }

        .location-info {
            font-size: 12px;
            color: #666;
        }

        .location-schedule {
            font-size: 12px;
            color: var(--green-primary);
            font-weight: 600;
            margin-top: 8px;
        }

        /* IMPACTO */
        .stats-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 16px;
            margin-bottom: 24px;
        }

        .stat-box {
            background: linear-gradient(135deg, var(--green-light), var(--green-primary));
            padding: 24px;
            border-radius: 16px;
            color: var(--white);
            text-align: center;
        }

        .stat-value {
            font-size: 32px;
            font-weight: 700;
            margin-bottom: 8px;
        }

        .stat-label {
            font-size: 12px;
            opacity: 0.9;
        }

        /* LIBRARY */
        .resource-card {
            background: var(--bg-light);
            padding: 16px;
            border-radius: 12px;
            margin-bottom: 12px;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .resource-card:hover {
            background: var(--green-light);
            transform: translateX(4px);
        }

        .resource-icon {
            font-size: 24px;
            margin-bottom: 8px;
        }

        .resource-title {
            font-size: 14px;
            font-weight: 600;
            color: var(--text-dark);
            margin-bottom: 4px;
        }

        .resource-desc {
            font-size: 12px;
            color: #666;
        }

        /* MENSAJE DE ERROR */
        .error-message {
            background: #ffcdd2;
            color: #b71c1c;
            padding: 12px 16px;
            border-radius: 8px;
            margin-bottom: 16px;
            font-size: 14px;
        }

        /* CONFETI */
        .confetti {
            position: fixed;
            width: 10px;
            height: 10px;
            background: var(--green-primary);
            pointer-events: none;
            animation: confettiFall 2s ease-out forwards;
        }

        @keyframes confettiFall {
            to {
                transform: translateY(300px) rotate(360deg);
                opacity: 0;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- PANTALLA DE BIENVENIDA -->
        <div id="welcome-screen">
            <h1 class="welcome-title">🌿 ReVístete</h1>
            <p class="welcome-subtitle">Sistema Circular de Gestión Textil en Pasto</p>

            <form id="registration-form">
                <div class="form-group">
                    <label>Nombre Completo *</label>
                    <input type="text" id="name" required>
                </div>

                <div class="form-group">
                    <label>Correo Electrónico *</label>
                    <input type="email" id="email" required>
                </div>

                <div class="form-group">
                    <label>Teléfono *</label>
                    <input type="tel" id="phone" required>
                </div>

                <div class="form-group">
                    <label>País *</label>
                    <select id="country" required>
                        <option value="">Selecciona tu país</option>
                        <option value="Colombia">Colombia</option>
                        <option value="Ecuador">Ecuador</option>
                        <option value="Perú">Perú</option>
                        <option value="Venezuela">Venezuela</option>
                    </select>
                </div>

                <div class="form-group">
                    <label>Barrio de Pasto *</label>
                    <select id="neighborhood" required>
                        <option value="">Selecciona tu barrio</option>
                        <option value="Centro">Centro</option>
                        <option value="San Juan">San Juan</option>
                        <option value="Chapal">Chapal</option>
                        <option value="Las Acacias">Las Acacias</option>
                        <option value="Nariño">Nariño</option>
                    </select>
                </div>

                <div id="form-error" class="error-message" style="display: none;"></div>

                <button type="submit" class="btn btn-primary">Registrarse</button>
            </form>
        </div>

        <!-- MODAL MISIÓN Y VISIÓN -->
        <div id="mission-modal" class="modal">
            <div class="modal-content">
                <h2 class="modal-title">Nuestra Misión y Visión</h2>

                <h3 class="section-subtitle">🎯 Misión</h3>
                <p class="modal-text">
                    Transformar el comportamiento de consumo textil en Pasto mediante una plataforma educativa, gamificada y conectada que reconozca el impacto ambiental positivo de cada acción responsable y promueva la economía circular.
                </p>

                <h3 class="section-subtitle">🌍 Visión</h3>
                <p class="modal-text">
                    Ser el referente regional en trazabilidad textil y sostenibilidad, donde cada ciudadano entienda el ciclo de vida de sus prendas y participe activamente en la reducción de residuos y la cultura del cuidado.
                </p>

                <div class="checkbox-group">
                    <input type="checkbox" id="mission-check">
                    <label for="mission-check">He entendido la misión y visión, deseo continuar</label>
                </div>

                <button class="btn btn-primary" id="confirm-mission" disabled>Continuar al Dashboard</button>
            </div>
        </div>

        <!-- DASHBOARD PRINCIPAL -->
        <div id="dashboard">
            <div class="header">
                <h1>¡Hola, <span id="user-name"></span>!</h1>
                <p>Tu impacto circular en Pasto</p>
            </div>

            <!-- MEDIDOR DE IMPACTO -->
            <div class="impact-meter">
                <div class="impact-label">Puntos Acumulados</div>
                <div id="impact-counter">0</div>
                <div class="impact-details">
                    <div class="impact-stat">
                        <div class="impact-stat-value" id="co2-saved">0</div>
                        <div class="impact-stat-label">kg CO₂ Ahorrado</div>
                    </div>
                    <div class="impact-stat">
                        <div class="impact-stat-value" id="water-saved">0</div>
                        <div class="impact-stat-label">L Agua Ahorrada</div>
                    </div>
                </div>
            </div>

            <!-- GRID DE ACCIONES -->
            <div class="actions-grid">
                <div class="action-card" onclick="showSection('prenda')">
                    <div class="action-icon">👕</div>
                    <div class="action-title">Mi Prenda</div>
                </div>
                <div class="action-card" onclick="showSection('care')">
                    <div class="action-icon">💚</div>
                    <div class="action-title">Conservar Vida Útil</div>
                </div>
                <div class="action-card" onclick="showSection('donate')">
                    <div class="action-icon">♻️</div>
                    <div class="action-title">Qué Hacer con Ella</div>
                </div>
                <div class="action-card" onclick="showSection('impact')">
                    <div class="action-icon">📊</div>
                    <div class="action-title">Ver Impacto</div>
                </div>
                <div class="action-card full-width" onclick="showSection('learn')">
                    <div class="action-icon">📚</div>
                    <div class="action-title">Aprender</div>
                </div>
            </div>
        </div>

        <!-- SECCIÓN: MI PRENDA -->
        <div id="prenda-section" class="section">
            <h2 class="section-title">👕 Mi Prenda</h2>
            
            <button class="btn btn-primary" style="margin-bottom: 24px;" onclick="scanPrenda()">📷 Escanear Etiqueta</button>

            <div id="prenda-result" style="display: none;">
                <div class="prenda-card">
                    <div class="prenda-info"><strong>Nombre:</strong> <span id="prenda-name"></span></div>
                    <div class="prenda-info"><strong>Material:</strong> <span id="prenda-material"></span></div>
                    <div class="prenda-info"><strong>Origen:</strong> <span id="prenda-origin"></span></div>
                    <div class="prenda-info"><strong>Proceso:</strong> <span id="prenda-process"></span></div>
                </div>
            </div>

            <button class="btn btn-secondary" style="margin-top: 16px;" onclick="goBack()">← Volver</button>
        </div>

        <!-- SECCIÓN: CUIDADOS -->
        <div id="care-section" class="section">
            <h2 class="section-title">💚 Conservar su Vida Útil</h2>

            <h3 class="section-subtitle">Recomendaciones de Cuidado</h3>

            <div id="care-list"></div>

            <button class="btn btn-secondary" style="margin-top: 16px;" onclick="goBack()">← Volver</button>
        </div>

        <!-- SECCIÓN: DONAR/RECICLAR -->
        <div id="donate-section" class="section">
            <h2 class="section-title">♻️ Qué Hacer con Ella</h2>

            <button class="btn btn-primary" style="margin-bottom: 16px;" onclick="showDonateMap()">🎁 Donar</button>
            <button class="btn btn-secondary" style="margin-bottom: 16px;" onclick="showRecycleSchedule()">♻️ Reciclar</button>

            <div id="donate-container" style="display: none;">
                <h3 class="section-subtitle">Puntos de Donación en Pasto</h3>
                <div id="map"></div>
                <div id="locations-list"></div>
            </div>

            <div id="recycle-container" style="display: none;">
                <h3 class="section-subtitle">Horarios de Recolección</h3>
                <div id="recycle-schedule"></div>
            </div>

            <button class="btn btn-secondary" style="margin-top: 16px;" onclick="goBack()">← Volver</button>
        </div>

        <!-- SECCIÓN: VER IMPACTO -->
        <div id="impact-section" class="section">
            <h2 class="section-title">📊 Tu Impacto</h2>

            <div class="stats-grid">
                <div class="stat-box">
                    <div class="stat-value" id="total-actions">0</div>
                    <div class="stat-label">Acciones Realizadas</div>
                </div>
                <div class="stat-box">
                    <div class="stat-value" id="total-points">0</div>
                    <div class="stat-label">Puntos Totales</div>
                </div>
                <div class="stat-box">
                    <div class="stat-value" id="co2-total">0</div>
                    <div class="stat-label">kg CO₂ Ahorrado</div>
                </div>
                <div class="stat-box">
                    <div class="stat-value" id="water-total">0</div>
                    <div class="stat-label">L Agua Ahorrada</div>
                </div>
            </div>

            <h3 class="section-subtitle">🏅 Tus Medallas</h3>
            <div id="medals-list"></div>

            <button class="btn btn-secondary" style="margin-top: 16px;" onclick="goBack()">← Volver</button>
        </div>

        <!-- SECCIÓN: APRENDER -->
        <div id="learn-section" class="section">
            <h2 class="section-title">📚 Biblioteca Educativa</h2>

            <h3 class="section-subtitle">Aspectos Ambientales</h3>
            <div class="resource-card" onclick="alert('📄 Impacto de la industria textil en el agua')">
                <div class="resource-icon">💧</div>
                <div class="resource-title">Impacto en el Agua</div>
                <div class="resource-desc">Cómo la moda consume millones de litros diarios</div>
            </div>

            <div class="resource-card" onclick="alert('📄 Emisiones de carbono en la producción textil')">
                <div class="resource-icon">🌍</div>
                <div class="resource-title">Huella de Carbono</div>
                <div class="resource-desc">El costo ambiental de cada prenda</div>
            </div>

            <h3 class="section-subtitle">Aspectos Sociales</h3>
            <div class="resource-card" onclick="alert('📄 Condiciones laborales en fábricas textiles')">
                <div class="resource-icon">👥</div>
                <div class="resource-title">Derechos Laborales</div>
                <div class="resource-desc">Realidades de los trabajadores textiles</div>
            </div>

            <h3 class="section-subtitle">Aspectos Políticos</h3>
            <div class="resource-card" onclick="alert('📄 Regulaciones y políticas de sostenibilidad')">
                <div class="resource-icon">⚖️</div>
                <div class="resource-title">Marco Legal</div>
                <div class="resource-desc">Leyes que promueven moda circular</div>
            </div>

            <button class="btn btn-secondary" style="margin-top: 16px;" onclick="goBack()">← Volver</button>
        </div>
    </div>

    <!-- NAVEGACIÓN INFERIOR -->
    <div class="bottom-nav">
        <button class="nav-icon" onclick="showSection('map')" title="Mapa">🗺️</button>
        <button class="nav-icon" onclick="showSection('medals')" title="Medallas">🏅</button>
        <button class="nav-icon" onclick="showSection('learn')" title="Biblioteca">📚</button>
        <button class="nav-icon" onclick="showSection('passport')" title="Pasaporte">📖</button>
    </div>

    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
    <script>
        // STATE
        let userData = null;
        let userStats = {
            points: 0,
            actions: [],
            co2: 0,
            water: 0,
            cares: []
        };

        // CUIDADOS DISPONIBLES
        const careItems = [
            { icon: '🚿', title: 'Lavar con agua fría', desc: 'Reduce energía 90%', points: 3 },
            { icon: '🌬️', title: 'Secar al aire', desc: 'Evita desgaste por calor', points: 2 },
            { icon: '🪡', title: 'Reparar desgarros', desc: 'Extiende vida útil', points: 5 },
            { icon: '🧺', title: 'Usar bolsa de malla', desc: 'Protege tus prendas', points: 2 },
            { icon: '🧴', title: 'Usar detergente ecológico', desc: 'Menos contaminación', points: 3 }
        ];

        // PUNTOS DE DONACIÓN (PASTO)
        const donationPoints = [
            { name: 'Fundación Circularidad', lat: 1.2136, lng: -77.2811, phone: '(2) 7311234', hours: 'Lunes-Viernes 9am-5pm' },
            { name: 'Centro de Acopio Verde', lat: 1.2100, lng: -77.2850, phone: '(2) 7312345', hours: 'Lunes-Sábado 8am-6pm' },
            { name: 'Punto Textil Sostenible', lat: 1.2150, lng: -77.2900, phone: '(2) 7313456', hours: 'Martes-Domingo 10am-4pm' }
        ];

        // HORARIOS DE RECICLAJE POR BARRIO
        const recycleSchedules = {
            'Centro': 'Lunes y Viernes 8:00 AM',
            'San Juan': 'Martes y Jueves 3:00 PM',
            'Chapal': 'Miércoles 10:00 AM',
            'Las Acacias': 'Martes y Sábado 2:00 PM',
            'Nariño': 'Lunes y Miércoles 4:00 PM'
        };

        // REGISTRO
        document.getElementById('registration-form').addEventListener('submit', function(e) {
            e.preventDefault();

            const name = document.getElementById('name').value.trim();
            const email = document.getElementById('email').value.trim();
            const phone = document.getElementById('phone').value.trim();
            const country = document.getElementById('country').value;
            const neighborhood = document.getElementById('neighborhood').value;

            if (!name || !email || !phone || !country || !neighborhood) {
                showError('Por favor completa todos los campos');
                return;
            }

            userData = { name, email, phone, country, neighborhood };
            localStorage.setItem('userData', JSON.stringify(userData));

            document.getElementById('welcome-screen').style.display = 'none';
            document.getElementById('mission-modal').classList.add('active');
        });

        function showError(msg) {
            const errorEl = document.getElementById('form-error');
            errorEl.textContent = msg;
            errorEl.style.display = 'block';
        }

        // MISIÓN Y VISIÓN
        document.getElementById('mission-check').addEventListener('change', function() {
            document.getElementById('confirm-mission').disabled = !this.checked;
        });

        document.getElementById('confirm-mission').addEventListener('click', function() {
            document.getElementById('mission-modal').classList.remove('active');
            showDashboard();
        });

        // DASHBOARD
        function showDashboard() {
            document.getElementById('dashboard').style.display = 'block';
            document.getElementById('user-name').textContent = userData.name.split(' ')[0];
            updateStats();
        }

        // NAVEGACIÓN
        function showSection(section) {
            document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
            
            switch(section) {
                case 'prenda':
                    document.getElementById('prenda-section').classList.add('active');
                    break;
                case 'care':
                    renderCareItems();
                    document.getElementById('care-section').classList.add('active');
                    break;
                case 'donate':
                    document.getElementById('donate-section').classList.add('active');
                    document.getElementById('donate-container').style.display = 'none';
                    document.getElementById('recycle-container').style.display = 'none';
                    break;
                case 'impact':
                    updateImpactStats();
                    document.getElementById('impact-section').classList.add('active');
                    break;
                case 'learn':
                    document.getElementById('learn-section').classList.add('active');
                    break;
            }
        }

        function goBack() {
            document.querySelectorAll('.section').forEach(s => s.classList.remove('active'));
            document.getElementById('dashboard').style.display = 'block';
        }

        // MI PRENDA
        function scanPrenda() {
            const prendasDB = [
                { name: 'Camiseta Algodón', material: '100% Algodón', origin: 'India', process: 'Tintura natural' },
                { name: 'Pantalón Denim', material: '100% Algodón', origin: 'Bangladesh', process: 'Teñido índigo' },
                { name: 'Chaqueta Poliéster', material: '80% Poliéster, 20% Algodón', origin: 'China', process: 'Sintético' }
            ];

            const random = prendasDB[Math.floor(Math.random() * prendasDB.length)];
            
            document.getElementById('prenda-name').textContent = random.name;
            document.getElementById('prenda-material').textContent = random.material;
            document.getElementById('prenda-origin').textContent = random.origin;
            document.getElementById('prenda-process').textContent = random.process;
            document.getElementById('prenda-result').style.display = 'block';

            addAction('Identificar prenda', 10);
        }

        // CUIDADOS
        function renderCareItems() {
            const careList = document.getElementById('care-list');
            careList.innerHTML = '';

            careItems.forEach((care, idx) => {
                const div = document.createElement('div');
                div.className = 'care-item';
                div.innerHTML = `
                    <div class="care-icon">${care.icon}</div>
                    <div class="care-text">
                        <h3>${care.title}</h3`*

