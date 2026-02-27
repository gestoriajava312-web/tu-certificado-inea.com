<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Validación Certificados INEA</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }
        body {
            background-color: #f5f5f5;
            padding: 20px;
        }
        .container {
            max-width: 600px;
            margin: 0 auto 20px auto;
            background-color: white;
            padding: 25px;
            border-radius: 8px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }
        h1 {
            color: #0056b3;
            text-align: center;
            margin-bottom: 25px;
            font-size: 1.8rem;
        }
        h2 {
            color: #333;
            margin-bottom: 15px;
            font-size: 1.4rem;
            border-bottom: 2px solid #0056b3;
            padding-bottom: 5px;
        }
        /* Secciones de búsqueda y registro */
        .seccion-form {
            display: flex;
            flex-direction: column;
            gap: 10px;
            margin-bottom: 25px;
            padding: 15px;
            background-color: #f8f9fa;
            border-radius: 6px;
        }
        .seccion-form input, .seccion-form select {
            padding: 10px;
            border: 1px solid #ddd;
            border-radius: 4px;
            font-size: 1rem;
        }
        .btn {
            padding: 10px;
            border: none;
            border-radius: 4px;
            font-size: 1rem;
            cursor: pointer;
            color: white;
        }
        .btn-azul { background-color: #0056b3; }
        .btn-azul:hover { background-color: #004494; }
        .btn-verde { background-color: #28a745; }
        .btn-verde:hover { background-color: #218838; }
        .btn-naranja { background-color: #ffc107; color: #212529; }
        .btn-naranja:hover { background-color: #e0a800; }
        /* Datos del certificado */
        .datos {
            display: grid;
            grid-template-columns: 1fr 2fr;
            gap: 12px;
            margin-bottom: 25px;
        }
        .etiqueta {
            font-weight: bold;
            color: #555;
        }
        .valor {
            color: #222;
        }
        .enlace {
            color: #0056b3;
            text-decoration: none;
        }
        .enlace:hover {
            text-decoration: underline;
        }
        /* QR y descargas */
        .contenedor-qr {
            text-align: center;
            margin: 20px 0;
            padding: 15px;
            border: 1px solid #ddd;
            border-radius: 6px;
        }
        .btn-descarga {
            display: block;
            width: 100%;
            padding: 12px;
            background-color: #28a745;
            color: white;
            text-align: center;
            text-decoration: none;
            border-radius: 4px;
            font-size: 1rem;
            margin-bottom: 15px;
        }
        .btn-descarga:hover {
            background-color: #218838;
        }
        footer {
            text-align: center;
            padding-top: 15px;
            border-top: 1px solid #ddd;
            color: #666;
            font-size: 0.9rem;
        }
        .alerta {
            padding: 10px;
            border-radius: 4px;
            margin-bottom: 15px;
            text-align: center;
        }
        .alerta-exito { background-color: #d4edda; color: #155724; }
        .alerta-error { background-color: #f8d7da; color: #721c24; }
    </style>
    <!-- Librerías externas -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/qrcode@1.5.1/build/qrcode.min.js"></script>
</head>
<body>
    <div class="container">
        <h1>Validación Certificados INEA</h1>
        
        <!-- Sección de búsqueda -->
        <h2>Buscar Certificado</h2>
        <div class="seccion-form">
            <input type="text" id="busqueda" placeholder="Ingresa CURP o Folio">
            <button class="btn btn-azul" onclick="buscarCertificado()">Buscar</button>
        </div>

        <!-- Sección para agregar nuevos certificados (base de datos local) -->
        <h2>Registrar Nuevo Certificado</h2>
        <div class="seccion-form">
            <input type="text" id="nuevoNombre" placeholder="Nombre completo">
            <select id="nuevoNivel">
                <option value="PRIMARIA">Primaria</option>
                <option value="SECUNDARIA">Secundaria</option>
                <option value="MEDIA SUPERIOR">Media Superior</option>
            </select>
            <input type="text" id="nuevoCURP" placeholder="CURP">
            <input type="text" id="nuevoPromedio" placeholder="Promedio">
            <button class="btn btn-naranja" onclick="registrarCertificado()">Registrar</button>
        </div>

        <!-- Contenido del certificado (oculto inicialmente) -->
        <div id="contenido-certificado" style="display: none;">
            <div id="alerta" class="alerta" style="display: none;"></div>
            
            <h2>DATOS DEL CERTIFICADO</h2>
            <div class="datos" id="datos-certificado"></div>
            
            <!-- Código QR para verificación -->
            <div class="contenedor-qr">
                <h3>Código QR de Verificación</h3>
                <div id="codigo-qr"></div>
                <p style="margin-top: 10px; color: #555;">Escanea para confirmar autenticidad</p>
            </div>
            
            <!-- Botones de descarga -->
            <a href="#" class="btn-descarga" onclick="generarPDF()">Descargar Certificado (PDF)</a>
            <button class="btn btn-verde" onclick="descargarQR()">Descargar Código QR</button>
            
            <footer>
                2026 - Instituto Nacional para la Educación de los Adultos
            </footer>
        </div>
    </div>

    <script>
        // Inicializar base de datos local con el certificado original
        document.addEventListener('DOMContentLoaded', () => {
            if (!localStorage.getItem('certificadosINEA')) {
                const certificadosIniciales = [
                    {
                        nombre: "CAMERINO GOLPE RUIZ",
                        nivel: "PRIMARIA",
                        curp: "GORC791125HVZLZM05",
                        promedio: "7.7 SIETE PUNTO SIETE",
                        claveTrabajo: "30FIA0001E",
                        fechaConclusion: "21/04/2010",
                        tipoDocumento: "CERTIFICADO",
                        fechaEmision: "12/05/2010",
                        lugarEmision: "VERACRUZ IGNACIO DE LA LLAVE, VER",
                        folio: "3f5c77a8-78f6-4afc-b3ac-e40fbb8e4c5a",
                        id: "1419142ec1f7ea",
                        autoridad: "MARCOS GODÍNEZ MONTES, DIRECTOR GENERAL",
                        numAutoridad: "00001000000510748198",
                        ligaValidacion: "#"
                    }
                ];
                localStorage.setItem('certificadosINEA', JSON.stringify(certificadosIniciales));
            }
        });

        // Función de búsqueda
        function buscarCertificado() {
            const textoBusqueda = document.getElementById('busqueda').value.trim().toUpperCase();
            const certificados = JSON.parse(localStorage.getItem('certificadosINEA'));
            const certificadoEncontrado = certificados.find(cert => 
                cert.curp.toUpperCase() === textoBusqueda || cert.folio.toUpperCase() === textoBusqueda
            );

            if (certificadoEncontrado) {
                mostrarCertificado(certificadoEncontrado);
                generarQR(certificadoEncontrado);
                mostrarAlerta('Certificado encontrado y verificado como AUTÉNTICO', 'exito');
            } else {
                document.getElementById('contenido-certificado').style.display = 'none';
                mostrarAlerta('Certificado no encontrado. Verifica los datos ingresados', 'error');
            }
        }

        // Mostrar datos del certificado
        function mostrarCertificado(cert) {
            const contenedorDatos = document.getElementById('datos-certificado');
            contenedorDatos.innerHTML = `
                <div class="etiqueta">Nombre:</div>
                <div class="valor">${cert.nombre}</div>
                <div class="etiqueta">Nivel:</div>
                <div class="valor">${cert.nivel}</div>
                <div class="etiqueta">CURP:</div>
                <div class="valor">${cert.curp}</div>
                <div class="etiqueta">Promedio:</div>
                <div class="valor">${cert.promedio}</div>
                <div class="etiqueta">Clave de trabajo:</div>
                <div class="valor">${cert.claveTrabajo || 'No registrada'}</div>
                <div class="etiqueta">Fecha de conclusión:</div>
                <div class="valor">${cert.fechaConclusion || 'No registrada'}</div>
                <div class="etiqueta">Tipo de documento:</div>
                <div class="valor">${cert.tipoDocumento || 'CERTIFICADO'}</div>
                <div class="etiqueta">Fecha de emisión:</div>
                <div class="valor">${cert.fechaEmision || 'No registrada'}</div>
                <div class="etiqueta">Lugar de emisión:</div>
                <div class="valor">${cert.lugarEmision || 'No registrado'}</div>
                <div class="etiqueta">Folio:</div>
                <div class="valor">${cert.folio}</div>
                <div class="etiqueta">ID:</div>
                <div class="valor">${cert.id || 'No registrado'}</div>
                <div class="etiqueta">Autoridad educativa:</div>
                <div class="valor">${cert.autoridad || 'No registrada'}</div>
                <div class="etiqueta">No. de certificado:</div>
                <div class="valor">${cert.numAutoridad || 'No registrado'}</div>
                <div class="etiqueta">Validación SIGED:</div>
                <div class="valor"><a href="${cert.ligaValidacion}" class="enlace">Liga de validación</a></div>
            `;
            document.getElementById('contenido-certificado').style.display = 'block';
        }

        // Generar código QR con datos de autenticidad
        function generarQR(cert) {
            const datosQR = `
                CERTIFICADO INEA AUTÉNTICO
                Nombre: ${cert.nombre}
                CURP: ${cert.curp}
                Folio: ${cert.folio}
                Fecha Emisión: ${cert.fechaEmision}
                Verificado el: ${new Date().toLocaleDateString('es-MX')}
            `;
            const contenedorQR = document.getElementById('codigo-qr');
            contenedorQR.innerHTML = '';
            QRCode.toCanvas(contenedorQR, datosQR, { width: 200 }, (error) => {
                if (error) console.error(error);
            });
        }

        // Registrar nuevo certificado en la base de datos local
        function registrarCertificado() {
            const nuevoCert = {
                nombre: document.getElementById('nuevoNombre').value.trim(),
                nivel: document.getElementById('nuevoNivel').value,
                curp: document.getElementById('nuevoCURP').value.trim().toUpperCase(),
                promedio: document.getElementById('nuevoPromedio').value.trim(),
                claveTrabajo: '',
                fechaConclusion: '',
                tipoDocumento: 'CERTIFICADO',
                fechaEmision: new Date().toLocaleDateString('es-MX'),
                lugarEmision: 'VERACRUZ IGNACIO DE LA LLAVE, VER',
                folio: generarFolioUnico(),
                id: generarIDUnico(),
                autoridad: 'MARCOS GODÍNEZ MONTES, DIRECTOR GENERAL',
                numAutoridad: '',
                ligaValidacion: '#'
            };

            if (nuevoCert.nombre && nuevoCert.curp && nuevoCert.promedio) {
                const certificados = JSON.parse(localStorage.getItem('certificadosINEA'));
                certificados.push(nuevoCert);
                localStorage.setItem('certificadosINEA', JSON.stringify(certificados));
                mostrarAlerta('Certificado registrado exitosamente', 'exito');
                // Limpiar campos
                document.getElementById('nuevoNombre').value = '';
                document.getElementById('nuevoCURP').value = '';
                document.getElementById('nuevoPromedio').value = '';
            } else {
                mostrarAlerta('Completa todos los campos obligatorios', 'error');
            }
        }

        // Generar folio y ID únicos
        function generarFolioUnico() {
            return crypto.randomUUID();
        }
        function generarIDUnico() {
            return Math.random().toString(36).substring(2, 14);
        }

        // Funciones de descarga
        function generarPDF() {
            const { jsPDF } = window.jspdf;
            const doc = new jsPDF('p', 'mm', 'a4');
            html2canvas(document.getElementById('datos-certificado')).then(canvas => {
                const imgData = canvas.toDataURL('image/png');
                const imgWidth = 210;
                const imgHeight = canvas.height * imgWidth / canvas.width;
                doc.addImage(imgData, 'PNG', 0, 30, imgWidth, imgHeight);
                doc.setFontSize(18);
                doc.text("Validación Certificado INEA", 105, 20, { align: 'center' });
                doc.save(`Certificado_${document.getElementById('busqueda').value}.pdf`);
            });
            return false;
        }

        function descargarQR() {
            const canvasQR = document.querySelector('#codigo-qr canvas');
            const link = document.createElement('a');
            link.download = `QR_Certificado_${document.getElementById('busqueda').value}.png`;
            link.href = canvasQR.toDataURL('image/png');
            link.click();
        }

        // Mostrar alertas
        function mostrarAlerta(mensaje, tipo) {
            const alerta = document.getElementById('alerta');
            alerta.textContent = mensaje;
            alerta.className = `alerta alerta-${tipo}`;
            alerta.style.display = 'block';
            setTimeout(() => alerta.style.display = 'none', 5000);
        }
    </script>
</body>
</html>
