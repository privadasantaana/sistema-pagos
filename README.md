
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Control de Mantenimiento - Privada Santa Ana</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
    
    <style>
        :root {
            --primary: #0b6bcb;
            --primary-hover: #0757aa;
            --success: #0a9f6e;
            --success-bg: #eafbf4;
            --danger: #dc2626;
            --danger-bg: #fef2f2;
            --warning: #b45309;
            --warning-bg: #fffbeb;
            --dark: #0f172a;
            --slate-600: #475569;
            --slate-500: #64748b;
            --white: #ffffff;
            --radius-xl: 20px;
            --radius-lg: 12px;
            --radius-md: 8px;
            --blue-deep: #073b73;
            --blue-bright: #1497e8;
            --green-bright: #19b981;
        }

        * { box-sizing: border-box; margin: 0; padding: 0; font-family: 'Plus Jakarta Sans', -apple-system, sans-serif; }
        
        body { 
            background:
                radial-gradient(circle at 8% 8%, rgba(20,151,232,.18), transparent 30%),
                radial-gradient(circle at 92% 18%, rgba(25,185,129,.15), transparent 28%),
                linear-gradient(135deg, #effaff 0%, #f6fffb 48%, #eef5ff 100%);
            color: var(--dark); 
            padding: 40px 15px; 
            display: flex; 
            justify-content: center; 
            min-height: 100vh;
        }

        .app-container { 
            width: 100%; 
            max-width: 620px; 
            background: rgba(255,255,255,.94); 
            padding: 32px; 
            border-radius: var(--radius-xl); 
            box-shadow: 0 24px 60px rgba(7,59,115,.12), 0 6px 18px rgba(10,159,110,.07); 
            border: 1px solid rgba(255,255,255,.88);
            backdrop-filter: blur(16px);
            position: relative;
            overflow: hidden;
            height: fit-content;
        }

        .app-container::before {
            content: '';
            position: absolute;
            top: 0; left: 0; right: 0; height: 5px;
            background: linear-gradient(90deg, var(--primary), var(--blue-bright), var(--green-bright));
        }

        .app-header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            margin-bottom: 24px;
        }

        .brand-logo { display: flex; align-items: center; gap: 12px; }

        .icon-box {
            width: 42px;
            height: 42px;
            background: linear-gradient(135deg, var(--primary), var(--green-bright));
            color: var(--white);
            border-radius: var(--radius-lg);
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 10px 24px rgba(11,107,203,.24);
        }

        .app-title { font-size: 1.25rem; font-weight: 700; color: var(--blue-deep); }
        .app-subtitle { font-size: 0.8rem; color: #56809a; font-weight: 500; }

        .tabs { 
            display: flex; 
            gap: 4px; 
            background: linear-gradient(135deg, #edf7fb, #f1fbf6);
            padding: 4px;
            border-radius: var(--radius-lg);
            margin-bottom: 20px; 
            border: 1px solid #e0edf0;
        }

        .tab { 
            flex: 1; 
            padding: 10px 16px; 
            border: 1px solid transparent; 
            background: transparent; 
            color: var(--slate-600);
            cursor: pointer; 
            border-radius: var(--radius-md); 
            font-weight: 600; 
            font-size: 0.88rem;
            transition: all 0.2s ease;
        }

        .tab.activa { 
            background: var(--white); 
            color: var(--primary); 
            border-color: rgba(20,151,232,.14); 
            box-shadow: 0 6px 16px rgba(11,107,203,.08);
        }

        .form-group { margin-bottom: 18px; }
        label { display: block; font-weight: 600; margin-bottom: 8px; font-size: 0.85rem; color: var(--blue-deep); }
        
        input[type="text"], input[type="password"], select { 
            width: 100%; 
            padding: 12px 14px; 
            border: 1px solid #dce8ee; 
            border-radius: var(--radius-lg); 
            font-size: 0.95rem; 
            outline: none;
            background: linear-gradient(180deg, #fff, #fbfeff);
            color: var(--dark);
        }

        select:disabled { background: #f1f5f9; cursor: not-allowed; opacity: 0.85; }

        .periodo-box {
            background: #ffffff;
            border: 1px solid #dce8ee;
            border-radius: var(--radius-lg);
            padding: 15px;
            margin-bottom: 18px;
        }

        .btn-submit { 
            width: 100%; 
            padding: 14px; 
            background: linear-gradient(135deg, var(--primary), var(--blue-bright) 58%, var(--green-bright));
            color: var(--white); 
            border: none; 
            border-radius: var(--radius-lg); 
            font-size: 0.95rem; 
            font-weight: 600; 
            cursor: pointer; 
            box-shadow: 0 12px 22px rgba(11,107,203,.22);
            margin-top: 8px;
        }

        .security-note {
            margin-top: 10px;
            padding: 10px 12px;
            border-radius: var(--radius-md);
            background: linear-gradient(135deg, #edf8ff, #ecfbf4);
            border: 1px solid #d7eee7;
            color: #356578;
            font-size: .8rem;
        }

        .alerta { padding: 14px; border-radius: var(--radius-lg); margin-top: 15px; font-size: 0.88rem; }
        .alerta.error { background: var(--danger-bg); color: #991b1b; border: 1px solid #fecaca; }
        .alerta.exito { background: var(--success-bg); color: #065f46; border: 1px solid #a7f3d0; }

        .sub-pantalla { display: none; }
        .sub-pantalla.activa { display: block; }

        .resumen-card {
            background: #ffffff;
            padding: 18px;
            border-radius: var(--radius-lg);
            border: 1px solid #e2e8f0;
            margin-top: 15px;
        }

        .badge {
            display: inline-block;
            padding: 3px 9px;
            border-radius: 999px;
            font-size: 0.75rem;
            font-weight: 700;
        }
        .badge-ok { background: var(--success-bg); color: #065f46; }
        .badge-warn { background: var(--danger-bg); color: #991b1b; }

        .recibo-item {
            margin-top: 10px;
            background: #f8fafc;
            padding: 12px;
            border-radius: var(--radius-md);
            border: 1px solid #e2e8f0;
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 10px;
            flex-wrap: wrap;
        }

        .btn-recibo {
            background: var(--primary);
            color: var(--white);
            border: none;
            padding: 7px 12px;
            border-radius: 6px;
            font-size: 0.78rem;
            font-weight: 600;
            cursor: pointer;
        }

        .recibo-fila {
            display: flex;
            justify-content: space-between;
            margin-bottom: 8px;
            font-size: 0.88rem;
        }

        .modal-recibo-overlay {
            display: none;
            position: fixed;
            inset: 0;
            background: rgba(15, 23, 42, 0.6);
            backdrop-filter: blur(4px);
            z-index: 999;
            justify-content: center;
            align-items: center;
            padding: 16px;
        }
        .modal-recibo-overlay.abierto { display: flex; }

        .recibo-papel {
            background: #ffffff;
            width: 100%;
            max-width: 860px;
            border-radius: 16px;
            padding: 24px;
            box-shadow: 0 25px 50px rgba(0,0,0,0.25);
            border: 1px solid #e2e8f0;
        }

        .recibo-header {
            border-bottom: 2px dashed #cbd5e1;
            padding-bottom: 14px;
            margin-bottom: 14px;
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
        }

        .recibo-total {
            border-top: 2px solid var(--dark);
            margin-top: 12px;
            padding-top: 10px;
            display: flex;
            justify-content: space-between;
            font-size: 1.05rem;
            font-weight: 700;
            color: var(--success);
        }

        .recibo-acciones {
            display: flex;
            gap: 10px;
            margin-top: 18px;
        }

        .btn-secundario {
            flex: 1;
            padding: 10px;
            border: 1px solid #cbd5e1;
            background: #f8fafc;
            color: var(--dark);
            border-radius: 8px;
            font-weight: 600;
            cursor: pointer;
        }

        @media print {
            body * { visibility: hidden; }
            .modal-recibo-overlay, .recibo-papel, .recibo-papel * { visibility: visible; }
            .modal-recibo-overlay { position: static; background: none; padding: 0; }
            .recibo-papel { box-shadow: none; border: none; max-width: 100%; }
            .recibo-acciones { display: none !important; }
        }


/* Hoja exterior blanca */
    .recibo-talonario .hoja-recibo {
      max-width: 820px;
      margin: 0 auto;
      background: #ffffff;
      padding: 18px;
      border-radius: 6px;
      box-shadow: 0 6px 20px rgba(0, 0, 0, 0.08);
    }

    /* Cuerpo principal del recibo estilo talonario */
    .recibo-talonario {
      position: relative;
      border: 2px solid #9e2433;
      border-radius: 16px;
      background: linear-gradient(180deg, #faecee 0%, #f7e3e6 100%);
      padding: 18px 22px 18px 22px;
      overflow: hidden;
    }

    /* Encabezado superior */
    .recibo-talonario .encabezado-top {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 14px;
      margin-bottom: 12px;
    }

    .recibo-talonario .marca-izq {
      display: flex;
      align-items: center;
      gap: 14px;
      flex-wrap: wrap;
    }

    .recibo-talonario .badge-recibo {
      background: #8f1d2c;
      color: #ffffff;
      font-size: 24px;
      font-weight: bold;
      padding: 6px 16px;
      border-radius: 4px;
      letter-spacing: 0.5px;
      line-height: 1.1;
    }

    .recibo-talonario .sub-privada {
      font-size: 12px;
      font-weight: bold;
      color: #8f1d2c;
      text-transform: uppercase;
      letter-spacing: 0.5px;
    }

    .recibo-talonario .linea-campo {
      display: flex;
      align-items: baseline;
      gap: 8px;
      font-size: 13px;
      font-weight: bold;
      color: #8f1d2c;
    }

    .recibo-talonario .linea-relleno {
      flex: 1;
      border-bottom: 1.5px solid #b55a66;
      min-width: 90px;
      padding: 0 6px 2px 6px;
      color: #1f1f1f;
      font-weight: 600;
      font-size: 13px;
    }

    .recibo-talonario .bloque-folio-monto {
      display: flex;
      flex-direction: column;
      align-items: flex-end;
      gap: 6px;
      min-width: 195px;
    }

    .recibo-talonario .folio-texto {
      font-size: 20px;
      font-weight: bold;
      color: #8f1d2c;
      letter-spacing: 0.5px;
    }

    .recibo-talonario .folio-texto span {
      color: #d92b3a;
      font-size: 24px;
    }

    .recibo-talonario .caja-pesos {
      display: flex;
      align-items: center;
      border: 2px solid #8f1d2c;
      background: #ffffff;
      width: 100%;
      height: 36px;
    }

    .recibo-talonario .simbolo-pesos {
      font-size: 20px;
      font-weight: bold;
      color: #8f1d2c;
      padding: 0 8px;
    }

    .recibo-talonario .valor-pesos {
      flex: 1;
      text-align: right;
      padding-right: 10px;
      font-size: 18px;
      font-weight: bold;
      color: #1f1f1f;
    }

    /* Filas de formulario */
    .recibo-talonario .fila {
      display: flex;
      align-items: baseline;
      gap: 8px;
      margin-bottom: 11px;
      font-size: 13px;
      font-weight: bold;
      color: #8f1d2c;
    }

    .recibo-talonario .fila .valor {
      flex: 1;
      border-bottom: 1.5px solid #b55a66;
      padding: 0 6px 2px 6px;
      color: #1f1f1f;
      font-weight: 600;
    }

    .recibo-talonario .sufijo-pesos {
      font-size: 14px;
      font-weight: bold;
      color: #8f1d2c;
      letter-spacing: 1px;
    }

    .recibo-talonario .checks-concepto {
      display: flex;
      flex-direction: column;
      gap: 7px;
      margin: 10px 0 12px 0;
    }

    .recibo-talonario .check-item {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 12px;
      font-weight: bold;
      color: #8f1d2c;
    }

    .recibo-talonario .cuadro-check {
      width: 15px;
      height: 15px;
      border: 1.5px solid #8f1d2c;
      background: #ffffff;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-size: 12px;
      color: #8f1d2c;
      flex-shrink: 0;
    }

    .recibo-talonario .fila-del-al {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 20px;
      margin: 10px 0 14px 0;
    }

    /* Parte inferior: tabla izquierda + métodos de pago */
    .recibo-talonario .pie-recibo {
      display: grid;
      grid-template-columns: 220px 1fr;
      gap: 18px;
      align-items: end;
      margin-top: 8px;
    }

    .recibo-talonario .tabla-resumen {
      width: 100%;
      border-collapse: collapse;
      border: 1.5px solid #8f1d2c;
      background: #f5d5da;
      font-size: 11px;
      font-weight: bold;
      color: #8f1d2c;
    }

    .recibo-talonario .tabla-resumen td {
      border: 1px solid #b55a66;
      padding: 5px 8px;
    }

    .recibo-talonario .tabla-resumen td.dato-resumen {
      background: #ffffff;
      color: #1f1f1f;
      text-align: right;
      min-width: 90px;
      font-weight: 600;
    }

    .recibo-talonario .metodos-y-firma {
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      gap: 14px;
      flex-wrap: wrap;
    }

    .recibo-talonario .metodos-lista {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .recibo-talonario .firma-bloque {
      flex: 1;
      min-width: 160px;
      text-align: center;
      font-size: 11px;
      font-weight: bold;
      color: #8f1d2c;
    }

    .recibo-talonario .firma-linea {
      border-bottom: 1.5px solid #8f1d2c;
      height: 24px;
      margin-bottom: 4px;
      color: #1f1f1f;
      font-style: italic;
      display: flex;
      align-items: flex-end;
      justify-content: center;
      padding-bottom: 2px;
    }

    
      .recibo-talonario .acciones-barra {
        display: none;
      }
      .recibo-talonario .hoja-recibo {
        box-shadow: none;
        padding: 0;
        max-width: 100%;
      }
    }
  
/* El formato de talonario se adapta al modal de la aplicación */
#contenidoReciboModal { max-width: 820px; width: 100%; padding: 14px; max-height: 92vh; overflow: auto; }
#contenidoReciboModal .hoja-recibo { max-width: 100%; margin: 0; padding: 0; box-shadow: none; background: #fff; }
#contenidoReciboModal .recibo-acciones { display:flex; gap:10px; margin-top:14px; }
@media (max-width: 640px) { #contenidoReciboModal { padding: 8px; } #contenidoReciboModal .recibo-talonario { padding: 12px; } #contenidoReciboModal .encabezado-top { flex-direction:column; } #contenidoReciboModal .bloque-folio-monto { align-items:flex-start; width:100%; } #contenidoReciboModal .fila-del-al { grid-template-columns:1fr; gap:8px; } #contenidoReciboModal .pie-recibo { grid-template-columns:1fr; } }
@media print { body * { visibility:hidden !important; } #modalRecibo, #modalRecibo *, #contenidoReciboModal, #contenidoReciboModal * { visibility:visible !important; } #modalRecibo { display:block !important; position:absolute !important; inset:0 !important; background:#fff !important; padding:0 !important; } #contenidoReciboModal { position:static !important; max-width:100% !important; max-height:none !important; overflow:visible !important; padding:0 !important; box-shadow:none !important; border:0 !important; } #contenidoReciboModal .recibo-acciones { display:none !important; } #contenidoReciboModal .hoja-recibo { padding:0 !important; } }

    </style>
</head>
<body>

<div class="app-container">
    <div class="app-header">
        <div class="brand-logo">
            <div class="icon-box">
                <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 2v20M17 5H9.5a3.5 3.5 0 0 0 0 7h5a3.5 3.5 0 0 1 0 7H6"/></svg>
            </div>
            <div>
                <h1 class="app-title">Privada Santa Ana</h1>
                <p class="app-subtitle">Control de Mantenimiento</p>
            </div>
        </div>
    </div>

    <!-- PESTAÑAS -->
    <div class="tabs">
        <button class="tab activa" onclick="cambiarSubTab('sub-pago', this)">Registrar Pago</button>
        <button class="tab" onclick="cambiarSubTab('sub-estado', this)">Consultar Estatus y Recibos</button>
    </div>

    <!-- PESTAÑA 1: REGISTRAR PAGO -->
    <div id="sub-pago" class="sub-pantalla activa">
        <form id="formPagoWeb" onsubmit="enviarPagoWeb(event)">
            <div class="form-group">
                <label>Selecciona tu Casa / Propietario</label>
                <select id="selectCasaPagoWeb" required onchange="seleccionarCasaWeb()">
                    <option value="">Cargando casas...</option>
                </select>
            </div>
            <input type="hidden" id="nombrePagoWeb">
            
            <div class="form-group">
                <label>Clave de Vecino (PIN Secreto)</label>
                <input type="password" id="clavePagoWeb" required placeholder="Ingresa tu clave de seguridad">
            </div>

            <div class="form-group">
                <label>Método de Pago</label>
                <select id="metodoPagoWeb" required>
                    <option value="Transferencia">Transferencia</option>
                    <option value="Efectivo">Efectivo</option>
                    <option value="Depósito">Depósito</option>
                </select>
            </div>

            <div class="periodo-box">
                <label style="margin-bottom:12px;">Periodo de Pago <small style="color:var(--slate-500);">(Cuota: $400/mes)</small></label>
                
                <div style="display: flex; gap: 10px; margin-bottom: 10px;">
                    <div style="flex: 1;">
                        <label style="font-size: 0.75rem; color: var(--slate-600);">Desde (Mes inicio):</label>
                        <select id="mesInicioWeb" disabled></select>
                    </div>
                    <div style="flex: 1;">
                        <label style="font-size: 0.75rem; color: var(--slate-600);">Año Inicio:</label>
                        <select id="anioInicioWeb" disabled></select>
                    </div>
                </div>

                <div style="display: flex; gap: 10px;">
                    <div style="flex: 1;">
                        <label style="font-size: 0.75rem; color: var(--slate-600);">Hasta qué mes pagas:</label>
                        <select id="mesFinWeb" required onchange="calcularMontoWeb()"></select>
                    </div>
                    <div style="flex: 1;">
                        <label style="font-size: 0.75rem; color: var(--slate-600);">Año Fin:</label>
                        <select id="anioFinWeb" required onchange="calcularMontoWeb()"></select>
                    </div>
                </div>

                <div class="security-note" id="infoCalculoWeb">Selecciona tu casa para tomar su mes de inicio.</div>
            </div>

            <div class="form-group">
                <label>Monto Total ($)</label>
                <input type="text" id="montoPagoWeb" readonly style="font-weight: 700; color: var(--success); font-size: 1.1rem;">
                <input type="hidden" id="totalMesesHidden">
            </div>

            <div class="form-group">
                <label>Comprobante (obligatorio para transferencia o depósito)</label>
                <input type="file" id="comprobantePagoWeb" accept="image/*,.pdf">
                <small>Para efectivo no se requiere comprobante. Todos los pagos quedan pendientes de autorización.</small>
            </div>
            <div class="security-note">El recibo oficial estará disponible después de la aprobación de Administración.</div>
            <iframe name="iframeComprobantePSA" style="display:none"></iframe>

            <button type="submit" class="btn-submit">Guardar Pago Nuevo</button>
        </form>
        <div id="mensajePagoWeb"></div>
    </div>

    <!-- PESTAÑA 2: CONSULTAR ESTATUS Y RECIBOS (SOLO REGISTROS NUEVOS) -->
    <div id="sub-estado" class="sub-pantalla">
        <div class="form-group">
            <label>Selecciona tu Casa</label>
            <select id="selectCasaConsultaWeb" required>
                <option value="">Cargando casas...</option>
            </select>
        </div>
        <div class="form-group">
            <label>Clave de Vecino (PIN Secreto)</label>
            <input type="password" id="claveConsultaWeb" required placeholder="Ingresa tu clave">
        </div>
        <button class="btn-submit" onclick="consultarEstadoVecinoWeb()">Consultar Mis Pagos y Estatus</button>
        <div id="resultadoEstadoWeb"></div>
    </div>
</div>

<!-- MODAL DE RECIBO GENERADO CON DATOS CAPTURADOS -->
<div id="modalRecibo" class="modal-recibo-overlay" onclick="cerrarModalFondo(event)">
    <div class="recibo-papel" id="contenidoReciboModal"></div>
</div>

<script>
    function cambiarSubTab(idSub, btn) {
        document.querySelectorAll('.sub-pantalla').forEach(p => p.classList.remove('activa'));
        document.getElementById(idSub).classList.add('activa');
        document.querySelectorAll('.tab').forEach(t => t.classList.remove('activa'));
        if(btn) btn.classList.add('activa');
    }

    function cerrarModalFondo(e) {
        if (e.target.id === 'modalRecibo') {
            document.getElementById('modalRecibo').classList.remove('abierto');
        }
    }

    function cerrarModalRecibo() {
        document.getElementById('modalRecibo').classList.remove('abierto');
    }
</script>

<script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-app.js";
    import { getDatabase, ref, push, set, update, onValue, get } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-database.js";

    const firebaseConfig = {
        apiKey: "AIzaSyAf8eaW4sgh6_nUZfEzqNaKUrAO8gx3n-4",
        authDomain: "pruebasreservas.firebaseapp.com",
        projectId: "pruebasreservas",
        storageBucket: "pruebasreservas.firebasestorage.app",
        messagingSenderId: "213210866260",
        appId: "1:213210866260:web:34f4a5b2a3ae847f6243c1"
    };

    const app = initializeApp(firebaseConfig);
    const db = getDatabase(app, "https://pruebasreservas-default-rtdb.firebaseio.com/");

    // Sustituye por la URL /exec de la aplicación web de Apps Script.
    const APPS_SCRIPT_UPLOAD_URL = "https://script.google.com/macros/s/AKfycbwYPH2auqNsibuQBJLNzFmsGsJswFk_Dw31IJGlYlxsJvIUN57y4s5v9WylB1yvXTpO/exec";

    const CUOTA_MENSUAL = 400;
    const MESES_BLOQUEO_PALAPA = 3;
    const mesesArr = ["Enero", "Febrero", "Marzo", "Abril", "Mayo", "Junio", "Julio", "Agosto", "Septiembre", "Octubre", "Noviembre", "Diciembre"];
    const mesesOrden = { "Enero": 1, "Febrero": 2, "Marzo": 3, "Abril": 4, "Mayo": 5, "Junio": 6, "Julio": 7, "Agosto": 8, "Septiembre": 9, "Octubre": 10, "Noviembre": 11, "Diciembre": 12 };

    window.listaCasasGlobal = [];
    window.recibosNuevosCache = {};

    function aPeriodoNum(anio, mesNombre) {
        const idx = mesesArr.indexOf(String(mesNombre || "").trim());
        if (idx === -1 || !anio) return -1;
        return parseInt(anio, 10) * 12 + idx;
    }

    // Convierte el último periodo cubierto al formato numérico, incluso
    // cuando el registro antiguo no tiene ultimoPeriodoNum.
    function obtenerUltimoPeriodoNum(ultimoPago) {
        const up = ultimoPago || {};
        if (Number.isFinite(Number(up.ultimoPeriodoNum)) && up.ultimoPeriodoNum !== '' && up.ultimoPeriodoNum !== null) {
            return Number(up.ultimoPeriodoNum);
        }
        if (up.ultimoAnioCubierto && up.ultimoMesCubierto) {
            return aPeriodoNum(up.ultimoAnioCubierto, up.ultimoMesCubierto);
        }
        // Compatibilidad con registros que solamente guardan el siguiente periodo.
        if (up.siguienteAnio && up.siguienteMes) {
            const siguiente = aPeriodoNum(up.siguienteAnio, up.siguienteMes);
            return siguiente >= 0 ? siguiente - 1 : -1;
        }
        return -1;
    }

    function siguienteDesdeNum(periodoNum) {
        const sig = periodoNum + 1;
        return {
            mes: mesesArr[sig % 12],
            anio: String(Math.floor(sig / 12))
        };
    }

    function calcularEstadoDeuda(ultimoPeriodoNum) {
        const hoy = new Date();
        const mesActualNum = hoy.getFullYear() * 12 + hoy.getMonth();

        if (typeof ultimoPeriodoNum !== 'number' || isNaN(ultimoPeriodoNum) || ultimoPeriodoNum < 0) {
            return { mesesAdeudo: MESES_BLOQUEO_PALAPA, bloqueoPalapa: true, cubiertoTexto: 'Sin registro' };
        }

        const mesesAdeudo = Math.max(0, mesActualNum - ultimoPeriodoNum);
        const bloqueoPalapa = mesesAdeudo >= MESES_BLOQUEO_PALAPA;
        const cubiertoTexto = `${mesesArr[ultimoPeriodoNum % 12]} ${Math.floor(ultimoPeriodoNum / 12)}`;

        return { mesesAdeudo, bloqueoPalapa, cubiertoTexto };
    }

    function inicializarOpcionesMeses() {
        const hoy = new Date();
        const anioActual = hoy.getFullYear();
        const mesActualNombre = mesesArr[hoy.getMonth()];

        const selIni = document.getElementById('mesInicioWeb');
        const selFin = document.getElementById('mesFinWeb');
        const aIni = document.getElementById('anioInicioWeb');
        const aFin = document.getElementById('anioFinWeb');

        selIni.innerHTML = ''; selFin.innerHTML = '';
        aIni.innerHTML = ''; aFin.innerHTML = '';

        mesesArr.forEach(m => {
            selIni.add(new Option(m, m));
            selFin.add(new Option(m, m));
        });

        for (let a = 2024; a <= anioActual + 5; a++) {
            aIni.add(new Option(String(a), String(a)));
            aFin.add(new Option(String(a), String(a)));
        }

        selIni.value = mesActualNombre;
        aIni.value = String(anioActual);
        selFin.value = mesActualNombre;
        aFin.value = String(anioActual);
    }

    inicializarOpcionesMeses();

    onValue(ref(db, 'casas'), (snapshot) => {
        const data = snapshot.val() || {};
        const selPago = document.getElementById('selectCasaPagoWeb');
        const selCons = document.getElementById('selectCasaConsultaWeb');
        const prevPago = selPago ? selPago.value : '';
        const prevCons = selCons ? selCons.value : '';

        let options = '<option value="">Elige tu casa...</option>';
        window.listaCasasGlobal = [];

        for (let id in data) {
            const casaObj = data[id] || {};
            const numCasa = String(casaObj.casa ?? id.replace(/^casa_0*/, '') ?? id);
            const prop = casaObj.propietario || '';
            const pin = casaObj.clave ?? '';

            window.listaCasasGlobal.push({
                idNodo: id,
                casa: numCasa,
                propietario: prop,
                clave: pin,
                ultimoPago: casaObj.ultimoPago || null
            });
            options += `<option value="${numCasa}">Casa ${numCasa} - ${prop}</option>`;
        }

        if (selPago) {
            selPago.innerHTML = options;
            if (prevPago) {
                selPago.value = prevPago;
                window.seleccionarCasaWeb();
            }
        }
        if (selCons) {
            selCons.innerHTML = options;
            if (prevCons) selCons.value = prevCons;
        }
    }, (error) => {
        console.error("Error leyendo /casas:", error);
        const msg = document.getElementById('mensajePagoWeb');
        if (msg) msg.innerHTML = `<div class="alerta error">❌ Error al leer /casas: ${error.message}</div>`;
    });

    window.seleccionarCasaWeb = function() {
        const casaSel = document.getElementById('selectCasaPagoWeb').value;
        const encontrada = window.listaCasasGlobal.find(c => String(c.casa) === String(casaSel));
        if (!encontrada) return;

        document.getElementById('nombrePagoWeb').value = encontrada.propietario;

        const hoy = new Date();
        let mesIni = mesesArr[hoy.getMonth()];
        let anioIni = String(hoy.getFullYear());

        const up = encontrada.ultimoPago || {};
        if (up.siguienteMes && up.siguienteAnio) {
            mesIni = String(up.siguienteMes).trim();
            anioIni = String(up.siguienteAnio).trim();
        } else {
            const ultimoNum = obtenerUltimoPeriodoNum(up);
            if (ultimoNum >= 0) {
                const sig = siguienteDesdeNum(ultimoNum);
                mesIni = sig.mes;
                anioIni = sig.anio;
            }
        }

        const selMesIni = document.getElementById('mesInicioWeb');
        const selAnioIni = document.getElementById('anioInicioWeb');
        const selMesFin = document.getElementById('mesFinWeb');
        const selAnioFin = document.getElementById('anioFinWeb');

        if (![...selAnioIni.options].some(o => o.value === anioIni)) {
            selAnioIni.add(new Option(anioIni, anioIni), 0);
        }
        if (![...selAnioFin.options].some(o => o.value === anioIni)) {
            selAnioFin.add(new Option(anioIni, anioIni), 0);
        }

        selMesIni.value = mesIni;
        selAnioIni.value = anioIni;
        selMesFin.value = mesIni;
        selAnioFin.value = anioIni;

        calcularMontoWeb();


    };

    window.calcularMontoWeb = function() {
        let mInicio = document.getElementById('mesInicioWeb').value;
        let aInicio = parseInt(document.getElementById('anioInicioWeb').value, 10);
        let mFin = document.getElementById('mesFinWeb').value;
        let aFin = parseInt(document.getElementById('anioFinWeb').value, 10);

        if (!mInicio || !mFin) return;

        let valInicio = aInicio * 12 + mesesOrden[mInicio];
        let valFin = aFin * 12 + mesesOrden[mFin];
        let totalMeses = (valFin - valInicio) + 1;

        const infoDiv = document.getElementById('infoCalculoWeb');

        if (totalMeses <= 0) {
            infoDiv.innerHTML = `<span style="color:var(--danger); font-weight:bold;">❌ El mes final debe ser posterior o igual al inicial.</span>`;
            document.getElementById('montoPagoWeb').value = '';
            document.getElementById('totalMesesHidden').value = 0;
            return;
        }

        let montoTotal = totalMeses * CUOTA_MENSUAL;
        document.getElementById('montoPagoWeb').value = `$${montoTotal} MXN`;
        document.getElementById('totalMesesHidden').value = totalMeses;
        infoDiv.innerHTML = `✅ Inicia en <strong>${mInicio} ${aInicio}</strong> · Paga hasta <strong>${mFin} ${aFin}</strong> (${totalMeses} mes(es)) · Total: <strong>$${montoTotal} MXN</strong>.`;
    };

    window.enviarPagoWeb = async function(event) {
        event.preventDefault();
        const casa = document.getElementById('selectCasaPagoWeb').value;
        const nombre = document.getElementById('nombrePagoWeb').value;
        const pin = document.getElementById('clavePagoWeb').value;
        const metodoPago = document.getElementById('metodoPagoWeb').value;
        const totalMeses = parseInt(document.getElementById('totalMesesHidden').value, 10);
        const archivo = document.getElementById('comprobantePagoWeb').files[0];
        const mensajeDiv = document.getElementById('mensajePagoWeb');
        if (!totalMeses || totalMeses <= 0) return mensajeDiv.innerHTML='<div class="alerta error">Periodo inválido.</div>';
        if ((metodoPago === 'Transferencia' || metodoPago === 'Depósito') && !archivo)
            return mensajeDiv.innerHTML='<div class="alerta error">Adjunta el comprobante de pago.</div>';
        if (archivo && archivo.size > 8*1024*1024)
            return mensajeDiv.innerHTML='<div class="alerta error">El archivo no debe superar 8 MB.</div>';
        const casaData = window.listaCasasGlobal.find(c => String(c.casa) === String(casa));
        if (!casaData || String(casaData.clave).trim() !== String(pin).trim())
            return mensajeDiv.innerHTML='<div class="alerta error">Casa o clave incorrecta.</div>';
        if (archivo && APPS_SCRIPT_UPLOAD_URL.includes('PEGAR_AQUI'))
            return mensajeDiv.innerHTML='<div class="alerta error">Primero configura la URL de Apps Script.</div>';
        mensajeDiv.innerHTML='<div class="alerta">Registrando pago pendiente...</div>';
        try {
            const mi=document.getElementById('mesInicioWeb').value, ai=document.getElementById('anioInicioWeb').value;
            const mf=document.getElementById('mesFinWeb').value, af=document.getElementById('anioFinWeb').value;
            const monto=totalMeses*CUOTA_MENSUAL, fecha=new Date().toLocaleDateString('en-CA');
            const refPago=push(ref(db,'pagos')), folio='PSA-'+refPago.key.slice(-6).toUpperCase();
            await set(refPago,{folio,casa:String(casa),propietario:nombre,monto,cuotaMensual:CUOTA_MENSUAL,
                mesesPagados:totalMeses,mesInicio:mi,anioInicio:Number(ai),mesFin:mf,anioFin:Number(af),
                periodo:`${mi} ${ai} a ${mf} ${af}`,metodoPago,fechaPago:fecha,estatus:'Pendiente',
                esNuevo:true,fecha:Date.now(),comprobanteEstado:archivo?'Pendiente de carga':'No requerido'});
            // El envío del comprobante usa POST de formulario a Apps Script; el pago permanece Pendiente.
            if (archivo) {
                const base64=await new Promise((resolve,reject)=>{const fr=new FileReader();fr.onload=()=>resolve(String(fr.result).split(',')[1]);fr.onerror=reject;fr.readAsDataURL(archivo);});
                const form=document.createElement('form'); form.method='POST'; form.action=APPS_SCRIPT_UPLOAD_URL;
                form.target='iframeComprobantePSA'; form.style.display='none';
                const values={action:'uploadProof',paymentId:refPago.key,fileName:archivo.name,mimeType:archivo.type,base64};
                Object.entries(values).forEach(([k,v])=>{const i=document.createElement('input');i.type='hidden';i.name=k;i.value=v;form.appendChild(i);});
                document.body.appendChild(form);form.submit();form.remove();
            }
            mensajeDiv.innerHTML=`<div class="alerta exito">✅ Pago ${folio} registrado como <strong>PENDIENTE DE AUTORIZACIÓN</strong>.<br>El adeudo no cambia hasta que Administración lo apruebe.</div>`;
            document.getElementById('formPagoWeb').reset(); inicializarOpcionesMeses();
        } catch(error) {
            console.error(error); mensajeDiv.innerHTML=`<div class="alerta error">No se pudo registrar: ${error.message}</div>`;
        }
    };

    window.consultarEstadoVecinoWeb = async function() {
        const casaSel = document.getElementById('selectCasaConsultaWeb').value;
        const claveIngresada = document.getElementById('claveConsultaWeb').value;
        const resultadoDiv = document.getElementById('resultadoEstadoWeb');

        if (!casaSel) {
            resultadoDiv.innerHTML = `<div class="alerta error">❌ Selecciona una casa.</div>`;
            return;
        }

        const casaData = window.listaCasasGlobal.find(c => String(c.casa) === String(casaSel));
        if (!casaData || String(casaData.clave).trim() !== String(claveIngresada).trim()) {
            resultadoDiv.innerHTML = `<div class="alerta error">❌ Casa o clave incorrecta.</div>`;
            return;
        }

        resultadoDiv.innerHTML = `<div class="alerta">Consultando la información guardada en Firebase...</div>`;

        try {
            // Lee pagos una sola vez. Además del historial /pagos, el resumen
            // se obtiene directamente de casas/{casa}/ultimoPago.
            const snapshot = await get(ref(db, 'pagos'));
            const pagosObj = snapshot.exists() ? (snapshot.val() || {}) : {};
            window.recibosNuevosCache = {};

            // No exigir esNuevo=true: los pagos anteriores pueden no tener esa bandera.
            const pagosCasa = Object.entries(pagosObj)
                .map(([id, p]) => ({ id, ...(p || {}) }))
                .filter(p => String(p.casa) === String(casaSel))
                .sort((a, b) => (Number(b.fecha) || 0) - (Number(a.fecha) || 0));

            const up = casaData.ultimoPago || {};
            const ultimoNum = obtenerUltimoPeriodoNum(up);
            const estadoDeuda = calcularEstadoDeuda(ultimoNum);
            const fechaUltimo = up.fechaPago || 'Sin registro';
            const folioUltimo = up.folio || 'Sin folio';
            const montoUltimo = Number(up.monto) || 0;
            const ultimoTexto = up.ultimoMesCubierto && up.ultimoAnioCubierto
                ? `${up.ultimoMesCubierto} ${up.ultimoAnioCubierto}`
                : (ultimoNum >= 0 ? `${mesesArr[ultimoNum % 12]} ${Math.floor(ultimoNum / 12)}` : 'Sin registro');

            let listaHtml = '';
            if (pagosCasa.length === 0) {
                listaHtml = `<p style="font-size:0.85rem; color:var(--slate-500); margin-top:8px;">No hay movimientos individuales guardados en /pagos para esta casa. Se muestra arriba el último pago guardado en la ficha de la casa, si existe.</p>`;
            } else {
                pagosCasa.forEach(p => {
                    const folio = p.folio || `PSA-${p.id.slice(-6).toUpperCase()}`;
                    const fechaPago = p.fechaPago || (p.fecha ? new Date(p.fecha).toISOString().slice(0, 10) : 'Sin fecha');
                    window.recibosNuevosCache[p.id] = {
                        folio,
                        casa: casaData.casa,
                        propietario: p.propietario || casaData.propietario,
                        periodo: p.periodo || `${p.mesInicio || ''} ${p.anioInicio || ''} a ${p.mesFin || ''} ${p.anioFin || ''}`,
                        mesesPagados: p.mesesPagados || 1,
                        monto: Number(p.monto) || 0,
                        metodoPago: p.metodoPago || 'No especificado',
                        fechaPago,
                        estatus: p.estatus || 'Registrado',
                        adeudoTexto: `${estadoDeuda.mesesAdeudo} mes(es)`
                    };

                    const estadoPago = String(p.estatus || 'Registrado');
                    listaHtml += `
                        <div class="recibo-item">
                            <div>
                                <div style="font-size:0.86rem;font-weight:700;">${window.recibosNuevosCache[p.id].periodo}</div>
                                <div style="font-size:0.76rem;color:var(--slate-600);">Folio: ${folio} · Fecha: ${fechaPago} · <strong>$${Number(p.monto)||0} MXN</strong></div>
                                <strong>Estatus: ${estadoPago}</strong>
                            </div>
                            ${estadoPago === 'Aprobado' ? `<button class="btn-recibo" onclick="abrirReciboNuevo('${p.id}')">Generar Recibo</button>` : ''}
                        </div>`;
                });
            }

            // Si Firebase tiene ultimoPago pero no tiene el pago individual en /pagos,
            // también permite generar un recibo con los datos que sí están guardados.
            if (Object.keys(up).length > 0 && pagosCasa.length === 0) {
                const idResumen = 'ultimoPagoCasa';
                window.recibosNuevosCache[idResumen] = {
                    folio: folioUltimo,
                    casa: casaData.casa,
                    propietario: casaData.propietario,
                    periodo: ultimoTexto,
                    mesesPagados: Number(up.mesesPagados) || 0,
                    monto: montoUltimo,
                    metodoPago: up.metodoPago || 'No especificado',
                    fechaPago: fechaUltimo,
                    estatus: 'Registrado',
                    adeudoTexto: `${estadoDeuda.mesesAdeudo} mes(es)`
                };
                listaHtml += `
                    <div class="recibo-item">
                        <div>
                            <div style="font-size:0.86rem; font-weight:700;">Último pago: ${ultimoTexto}</div>
                            <div style="font-size:0.76rem; color:var(--slate-600);">Folio: ${folioUltimo} · Fecha: ${fechaUltimo} · <strong>$${montoUltimo} MXN</strong></div>
                        </div>
                        <button class="btn-recibo" onclick="abrirReciboNuevo('${idResumen}')">Generar Recibo</button>
                    </div>
                `;
            }

            resultadoDiv.innerHTML = `
                <div class="resumen-card">
                    <div class="recibo-fila"><strong>Propietario:</strong> <span>${casaData.propietario} (Casa ${casaData.casa})</span></div>
                    <div class="recibo-fila"><strong>Último mes cubierto:</strong> <span>${ultimoTexto}</span></div>
                    <div class="recibo-fila"><strong>Último folio:</strong> <span>${folioUltimo}</span></div>
                    <div class="recibo-fila"><strong>Fecha del último pago:</strong> <span>${fechaUltimo}</span></div>
                    <div class="recibo-fila"><strong>Monto del último pago:</strong> <span>$${montoUltimo.toLocaleString('es-MX')} MXN</span></div>
                    <div class="recibo-fila">
                        <strong>Meses de adeudo:</strong>
                        <span class="badge ${estadoDeuda.bloqueoPalapa ? 'badge-warn' : 'badge-ok'}">${estadoDeuda.mesesAdeudo} mes(es)</span>
                    </div>
                    <div class="recibo-fila">
                        <strong>Área de Palapa:</strong>
                        <span style="color:${estadoDeuda.bloqueoPalapa ? 'var(--danger)' : 'var(--success)'}; font-weight:700;">
                            ${estadoDeuda.bloqueoPalapa ? 'BLOQUEADA (3 o más meses)' : 'Permitida'}
                        </span>
                    </div>
                    <hr style="margin:12px 0; border:none; border-top:1px solid #e2e8f0;">
                    <h6 style="font-size:0.88rem; font-weight:700; color:var(--blue-deep);">Historial de pagos y recibos:</h6>
                    ${listaHtml}
                </div>
            `;
        } catch (error) {
            console.error('Error consultando pagos:', error);
            resultadoDiv.innerHTML = `<div class="alerta error">❌ No se pudo consultar Firebase: ${error.message}. Revisa las reglas de lectura de la base de datos y la conexión.</div>`;
        }
    };

    function numeroALetrasPesos(valor) {
        const n = Number(valor) || 0;
        const entero = Math.floor(n);
        const centavos = Math.round((n - entero) * 100);
        const unidades = ['CERO','UNO','DOS','TRES','CUATRO','CINCO','SEIS','SIETE','OCHO','NUEVE'];
        const especiales = ['DIEZ','ONCE','DOCE','TRECE','CATORCE','QUINCE','DIECISÉIS','DIECISIETE','DIECIOCHO','DIECINUEVE','VEINTE'];
        const decenas = ['', '', 'VEINTE','TREINTA','CUARENTA','CINCUENTA','SESENTA','SETENTA','OCHENTA','NOVENTA'];
        const centenas = ['', 'CIENTO','DOSCIENTOS','TRESCIENTOS','CUATROCIENTOS','QUINIENTOS','SEISCIENTOS','SETECIENTOS','OCHOCIENTOS','NOVECIENTOS'];
        function menorMil(x) {
            if (x === 0) return '';
            if (x === 100) return 'CIEN';
            let out = '';
            if (x >= 100) { out += centenas[Math.floor(x/100)] + ' '; x %= 100; }
            if (x <= 20 && x >= 10) out += especiales[x-10];
            else if (x < 10) out += unidades[x];
            else {
                const d = Math.floor(x/10), u=x%10;
                out += decenas[d] + (u ? ' Y ' + unidades[u] : '');
            }
            return out.trim();
        }
        let letras = '';
        if (entero >= 1000000) {
            const mill = Math.floor(entero/1000000);
            letras += (mill===1?'UN MILLÓN':menorMil(mill)+' MILLONES') + ' ';
        }
        const miles = Math.floor((entero%1000000)/1000);
        if (miles) letras += (miles===1?'MIL':menorMil(miles)+' MIL') + ' ';
        const resto = entero%1000;
        if (resto || !letras) letras += menorMil(resto);
        return `${letras.trim()} PESOS ${String(centavos).padStart(2,'0')}/100 M.N.`;
    }

    function separarPeriodoRecibo(periodo) {
        const partes = String(periodo || '').split(/\s+a\s+/i);
        return { del: (partes[0] || periodo || 'Sin registro').trim(), al: (partes[1] || partes[0] || periodo || 'Sin registro').trim() };
    }

    window.abrirReciboNuevo = function(idPago) {
        const r = window.recibosNuevosCache[idPago];
        if (!r) return;
        const periodos = separarPeriodoRecibo(r.periodo);
        const monto = Number(r.monto) || 0;
        const metodo = String(r.metodoPago || '').toLowerCase();
        const contenido = document.getElementById('contenidoReciboModal');
        contenido.innerHTML = `
            <div class="hoja-recibo">
              <div class="recibo-talonario">
                <div class="encabezado-top">
                  <div class="marca-izq">
                    <div><div class="badge-recibo">Recibo</div><div class="sub-privada">Privada Santa Ana</div></div>
                    <div class="linea-campo"><span>FECHA</span><div class="linea-relleno" id="reciboFecha"></div></div>
                  </div>
                  <div class="bloque-folio-monto">
                    <div class="folio-texto">No. <span id="reciboFolio"></span></div>
                    <div class="caja-pesos"><span class="simbolo-pesos">$</span><div class="valor-pesos" id="reciboMonto"></div></div>
                  </div>
                </div>
                <div class="fila"><span>DE</span><div class="valor" id="reciboDe"></div></div>
                <div class="fila"><div class="valor" id="reciboLetra"></div><span class="sufijo-pesos">PESOS</span></div>
                <div class="checks-concepto">
                  <div class="check-item"><span class="cuadro-check" id="chkMantenimiento">✓</span><span>POR CONCEPTO DE CUOTA DE MANTENIMIENTO</span></div>
                  <div class="check-item"><span class="cuadro-check" id="chkOtroConcepto"></span><span>POR CONCEPTO DE</span><div class="linea-relleno" id="reciboConceptoExtra"></div></div>
                </div>
                <div class="fila-del-al">
                  <div class="fila"><span>DEL</span><div class="valor" id="reciboDel"></div></div>
                  <div class="fila"><span>AL</span><div class="valor" id="reciboAl"></div></div>
                </div>
                <div class="pie-recibo">
                  <table class="tabla-resumen"><tr><td>A CUENTA</td><td class="dato-resumen" id="reciboACuenta"></td></tr><tr><td>PAGADO</td><td class="dato-resumen" id="reciboPagado"></td></tr><tr><td>ADEUDO</td><td class="dato-resumen" id="reciboAdeudo"></td></tr></table>
                  <div class="metodos-y-firma">
                    <div class="metodos-lista">
                      <div class="check-item"><span class="cuadro-check" id="chkEfectivo"></span><span>EFECTIVO</span></div>
                      <div class="check-item"><span class="cuadro-check" id="chkTransferencia"></span><span>TRANSFERENCIA</span></div>
                      <div class="check-item"><span class="cuadro-check" id="chkDeposito"></span><span>DEPÓSITO</span></div>
                    </div>
                    <div class="firma-bloque"><div class="firma-linea" id="reciboRecibio">Administración PSA</div><span>RECIBIÓ</span></div>
                  </div>
                </div>
              </div>
            </div>
            <div class="recibo-acciones">
              <button class="btn-secundario" onclick="cerrarModalRecibo()">Cerrar</button>
              <button class="btn-recibo" style="flex:1; padding:10px;" onclick="window.print()">Imprimir / Guardar PDF</button>
            </div>`;
        const setText = (id, value) => { const el=document.getElementById(id); if(el) el.textContent=value; };
        setText('reciboFecha', r.fechaPago || 'Sin registro');
        setText('reciboFolio', r.folio || 'SIN FOLIO');
        setText('reciboMonto', monto.toFixed(2));
        setText('reciboDe', `Casa ${String(r.casa).padStart(2,'0')} — ${r.propietario || ''}`);
        setText('reciboLetra', numeroALetrasPesos(monto));
        setText('reciboDel', periodos.del);
        setText('reciboAl', periodos.al);
        setText('reciboACuenta', `$${(Number(r.aCuenta)||0).toFixed(2)}`);
        setText('reciboPagado', `$${monto.toFixed(2)}`);
        setText('reciboAdeudo', r.adeudoTexto || 'No disponible');
        setText('chkEfectivo', metodo.includes('efectivo') ? '✓' : '');
        setText('chkTransferencia', metodo.includes('transfer') ? '✓' : '');
        setText('chkDeposito', (metodo.includes('deposit') || metodo.includes('depósito')) ? '✓' : '');
        document.getElementById('modalRecibo').classList.add('abierto');
    };
</script>

</body>
</html>
