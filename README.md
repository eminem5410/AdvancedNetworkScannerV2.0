🌐 Advanced Network Scanner Pro
Una herramienta de administración de redes profesional, moderna y de código abierto para Windows. Diseñada para escaneos rápidos, detección de dispositivos, análisis avanzado y configuración de red.

Icono

✨ Características Principales
Este escáner no solo lista direcciones IP; es una completa herramienta de gestión y análisis de red.

🔍 Escaneo e Inteligencia de Red
Auto-Detección de Subred: Detecta automáticamente tu red local (192.168.x.x, 10.0.x.x, etc.) al iniciar.
Rango Personalizable: Permite escanear rangos completos de IP (ej: 192.168.1.1 hasta 192.168.1.255).
Escaneo Paralelo Rápido: Optimizado para escanear cientos de dispositivos en segundos usando hilos paralelos.
Identificación por MAC: Resuelve direcciones MAC para determinar el fabricante.
Clasificación Automática: Identifica el tipo de dispositivo visualmente:
🔴 Router/AP (Routers y Puntos de Acceso)
🔵 Smartphone/Tablet (Apple, Samsung, Xiaomi, etc.)
🟡 Smart TV (Samsung, LG, Sony, Hisense)
⚪ PC/Laptop (Intel, Realtek)
Ordenamiento Inteligente: Los dispositivos "Online" se ordenan automáticamente arriba de la lista.
Estado en Tiempo Real: Indicadores de Latencia (ms) y estado (Online/Offline) con colores.
IP Pública Detectada: Muestra automáticamente la IP externa de tu conexión.
⚡ Acciones Remotas (Doble Clic en Dispositivo)
Al hacer doble clic en cualquier dispositivo de la lista, se abre un panel de acciones avanzadas:

🌐 Navegador Web: Abre http://[IP] automáticamente en tu navegador.
📁 Carpetas Compartidas (SMB): Abre el Explorador de Windows en \\[IP].
⚡ Wake-on-LAN (WOL): Envía "Magic Packets" para encender remotamente PCs apagadas (requiere MAC válida y BIOS configurada).
💻 Conexión Remota (RDP): Lanza mstsc.exe para conectarte vía Escritorio Remoto.
🔌 Escáner de Puertos: Escanea automáticamente puertos comunes (FTP, SSH, Telnet, HTTP, HTTPS, SMB, MySQL, PostgreSQL, VNC, etc.) y muestra los abiertos.
🧠 Traceroute Visual: Muestra la ruta completa de los paquetes (saltos) hasta el destino en un formato de terminal visual.
📋 Copiar IP: Copia la dirección IP al portapapeles.
📊 Gestión de Datos: Exportar a Excel (CSV) un reporte detallado (IP, Hostname, MAC, Status, Latencia) compatible con Microsoft Excel.
📊 Herramientas Visuales y Analíticas (Barra Superior)
Desde la barra de herramientas principal, accede a potentes utilidades de red independientes:

🗺️ Mapa de Red Visual: Representación topológica de tu red en tiempo real. Tu PC en el centro y los dispositivos orbitando alrededor, con líneas de conexión codificadas por latencia (Verde/Amarillo/Rojo).
📈 Monitor de Latencia: Gráfico en tiempo real que monitorea el ping de un dispositivo específico segundo a segundo para diagnosticar inestabilidad.
📶 Escáner WiFi: Escanea el aire buscando redes inalámicas cercanas, mostrando señal, canal, seguridad y BSSID.
🌍 Geolocalización IP: Consulta la ubicación geográfica de cualquier IP externa (País, Ciudad, ISP).
⚙️ Gestión de DNS (DNS Jumper): Cambia los servidores DNS de tu red rápidamente (Google, Cloudflare, OpenDNS, etc.) sin entrar en configuraciones de Windows.
🛠️ Gestor de IP (IP Manager): Cambia la configuración de tu red de Automática (DHCP) a Estática manual (IP, Máscara, Gateway) con un solo clic.
🚀 Test de Velocidad: Prueba de ancho de banda de bajada y subida utilizando la infraestructura de Cloudflare para medir la velocidad real de tu conexión.
🎨 Interfaz y Experiencia de Usuario
Tema Oscuro Profesional: Interfaz inspirada en IDEs modernos (VS Code / Visual Studio) para reducir la fatiga visual.
Consistencia Visual: Todas las herramientas (Mapa, Traceroute, DNS, WiFi, etc.) mantienen el mismo diseño oscuro de alto contraste para una experiencia unificada.
Indicador de Progreso: Barras de carga visuales mientras escanea la red o ejecuta tests.
Icono Personalizado: Identidad visual única.
📸 Pantallas Implementadas
Escáner Principal: Tabla de dispositivos con filtros de estado y latencia.
Ventana de Acciones: Panel unificado para Traceroute, Escaneo de Puertos y acciones rápidas.
Mapa de Red: Canvas interactivo con gráfico radial de topología.
Monitor de Latencia: Gráfico de líneas en tiempo real.
Escáner WiFi: Tabla de redes cercanas con intensidad de señal y seguridad.
DNS Jumper: Selector de adaptador y servidores DNS preconfigurados.
Gestor de IP: Panel para configuración estática vs dinámica.
Speed Test: Velocímetro visual con mediciones de Ping, Descarga y Subida.
🚀 Instalación y Uso
Descarga la última versión en la sección Releases.
Ejecuta AdvancedScanner.App.exe.
El programa detectará tu red automáticamente.
Haz clic en "INICIAR ESCANEO RÁPIDO".
Haz Doble Clic sobre cualquier dispositivo para ver sus detalles y acciones avanzadas.
Utiliza la barra de herramientas superior para acceder al Mapa, WiFi, DNS, IP Config y Speed Test.
🛠️ Stack Tecnológico
Lenguaje: C# (.NET 8.0)
Framework: WPF (Windows Presentation Foundation)
Patrón de Diseño: MVVM (Model-View-ViewModel)
Sistema Operativo: Windows 10/11
📄 Licencia
Este proyecto es de código abierto. Siéntete libre de usarlo y mejorarlo.

👨‍💻 Desarrollado por Pablo Diez
