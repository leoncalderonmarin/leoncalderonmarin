# 🚀 TAOS Fleet & Operations Platform

Plataforma integral, unificada e inteligente para la gestión de transporte ejecutivo, monitoreo satelital en tiempo real, control de flota, mantenimiento preventivo/correctivo y automatización operativa para **TAOS**.

---

## 📌 ¿Qué es este sistema y hacia dónde se dirige?

Este software no es un proyecto aislado; constituye el **core backend unificado** de una solución integral diseñada para controlar toda la operación de transporte ejecutivo y turístico. El ecosistema abarca:

1. **Monitoreo Satelital y Mapa Interactivo (GPS):** Recepción en tiempo real de las tramas de geolocalización de las unidades (`/api/gps`) reflejadas en tableros interactivos para la supervisión de la flota.
2. **Control Integral de Mantenimiento:** Gestión de servicios mecánicos, hojalatería, pintura y verificaciones ambientales mediante semáforos de estado para asegurar la disponibilidad operativa.
3. **Semáforos y Registros de Puntualidad:** Seguimiento automatizado del desempeño de los operadores, con métricas de puntualidad y reportes matutinos diarios integrados con Inteligencia Artificial.
4. **Expediente e Historial del Operador:** Control individualizado por chofer, bitácora de viajes realizados, confirmación de servicios culminados con éxito y consulta de acumulados históricos accesibles de manera interactiva (por ejemplo, consultándoselo directamente a Gemini).
5. **Portal Móvil para Operadores:** Acceso móvil directo para que cada operador consulte su información personal, realice trámites de aclaraciones de puntualidad, reporte incidencias, suba registros fotográficos (como evidencias en caso de accidentes) y gestione su día a día sin requerir privilegios de servidor.
6. **Automatización Inteligente con WhatsApp:** Envío de reportes de tráfico de la CDMX generados automáticamente a las 5:30 a. m. mediante búsqueda web en tiempo real (Anthropic Claude), además de alertas y notificaciones a grupos de trabajo.

---

## 🛠️ Arquitectura Tecnológica

El sistema está desarrollado con tecnologías modernas y ligeras optimizadas para la nube (Render):

* **Node.js & Express:** Servidor backend, manejo de APIs RESTful y rutas web.
* **WhatsApp Web API (`whatsapp-web.js`):** Automatización de mensajería, sesión persistente y gestión de chats.
* **Node-Cron:** Programador de tareas automáticas para los reportes diarios.
* **Puppeteer:** Automatización de navegador para mantener la sesión activa de WhatsApp en entornos en la nube.

---

## 📂 Estructura del Repositorio

* `server.js` — Núcleo del servidor, endpoints GPS, webhooks de WhatsApp y tareas programadas.
* `flota.js` — Módulo de gestión de flota, operadores, mantenimientos y semáforos operativos.
* `.wwebjs_auth/` — Directorio de persistencia local para la sesión de WhatsApp y bases de datos JSON (`taos-datos.json`, `taos-flota.json`).

---

## ⚙️ Variables de Entorno (Configuración en Render)

Para que la aplicación opere correctamente en producción, debes configurar las siguientes variables:

| Variable | Descripción |
| :--- | :--- |
| `PORT` | Puerto del servidor (por defecto 3000). |
| `WHATSAPP_PAIR_PHONE` | Número telefónico para vincular WhatsApp. |
| `WHATSAPP_REPORTE_DESTINO` | ID del chat o grupo de destino para los reportes (`@g.us` o `@c.us`). |
| `ADMIN_TOKEN` | Token secreto de acceso para paneles administrativos. |
| `VISOR_TOKEN` | Token para tableros de lectura de flota. |
| `ANTHROPIC_API_KEY` | Llave de API de Anthropic para la generación de reportes de tráfico con IA. |
