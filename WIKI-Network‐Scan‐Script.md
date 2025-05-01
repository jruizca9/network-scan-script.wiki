## 🛠️ Uso

   **bash port-scan.sh <IP> <PUERTO_INICIAL> <PUERTO_FINAL> [TIMEOUT]**

Explitación.:

  <IP> — Dirección IP o nombre de host a escanear (ej: 127.0.0.1 o localhost)
  <PUERTO_INICIAL> — Puerto desde donde iniciar el escaneo
  <PUERTO_FINAL> — Último puerto a escanear
  [TIMEOUT] — (Opcional) Tiempo de espera por puerto en segundos (por defecto: 1s)

🧪 Ejemplos:
bash
Copiar
Editar
bash port-scan.sh localhost 1 100
bash port-scan.sh 192.168.1.10 20 2000 2


📄 Salida esperada
bash
Copiar
Editar
[+] Puerto 22 abierto
[+] Puerto 80 abierto
...
Escaneo completado. Resultados guardados en resultados.txt

📁 Archivos
   port-scan.sh → El script principal
   resultados.txt → Archivo generado automáticamente con los puertos abiertos detectados

🔐 Requisitos
    Bash
    netcat (nc)
    timeout (normalmente ya incluido en sistemas GNU)

🎓 Propósito
Este proyecto tiene fines educativos y está orientado a reforzar mis conocimientos en:
   Scripting con Bash
   Fundamentos de redes y escaneo de puertos
   Herramientas básicas de pentesting en Kali Linux

📜 Licencia
   MIT License – libre para usar, modificar y compartir con atribución.

🤖 Estado del proyecto
   ✅ Funcional — En desarrollo continuo conforme avanzo en mis estudios.

☕ Contacto
   ¿Feedback, mejoras o errores? ¡Bienvenidos!