# 🏰 Vertex Hub - El Ecosistema Definitivo de Automatización Digital

![Vertex Hub Banner](vertex.png)

[![Discord.js](https://img.shields.io/badge/discord.js-v14-blue?style=for-the-badge&logo=discord)](https://discord.js.org/)
[![Node.js](https://img.shields.io/badge/Node.js-v18+-green?style=for-the-badge&logo=node.js)](https://nodejs.org/)
[![Arquitectura](https://img.shields.io/badge/Arquitectura-Modular-orange?style=for-the-badge)](https://github.com/dazorn/vertex-hub)

**Vertex Hub** es un ecosistema de vanguardia y alto rendimiento diseñado para automatizar y profesionalizar el comercio digital dentro de la plataforma Discord. Más que un simple bot, representa una infraestructura completa para la gestión de servicios, retención de clientes y automatización de servidores, construida bajo una filosofía de "Calidad Absoluta".

---

## 💎 Filosofía del Proyecto
El mercado digital a menudo es caótico. Vertex Hub nace para resolver tres problemas fundamentales:
1.  **Ventas sin Fricción**: Transformando consultas de servicios complejas en pedidos automatizados y estructurados.
2.  **Estética Inmersiva**: Un lenguaje visual "Dark Premium" que genera confianza inmediata.
3.  **Mantenimiento Cero**: Configuración autónoma del servidor y sistemas autodidactas que permiten a los fundadores centrarse en el crecimiento, no en la gestión manual.

---

## 🚀 Sistemas Principales y Funcionalidades

### 🛒 Marketplace de Alta Fidelidad (`/tienda`)
Nuestro sistema de tienda dinámica utiliza las capacidades más recientes de la API de Discord para ofrecer una experiencia de compra fluida y no intrusiva.
*   **Interfaz Persistente**: Actualiza los mensajes existentes para evitar la saturación de canales.
*   **Navegación Intuitiva**: Diseños categorizados para Servidores, Diseño Web, Bots y Branding.
*   **Precios en Tiempo Real**: Ajustes dinámicos controlados directamente mediante comandos administrativos.

### 🎫 Gestión Élite de Tickets y Flujos de Trabajo
El núcleo de Vertex Hub es su sofisticada cadena de suministro de servicios:
*   **Ciclo de Vida Automatizado**: Desde la inicialización con `/pedido` hasta la entrega final del producto.
*   **Analíticas Internas**: Seguimiento del rendimiento del staff y volumen de pedidos.
*   **Motor de Transcripción**: Registro automático de todas las interacciones con el cliente para control de calidad.
*   **Integración de Feedback**: Sistema de valoración de 5 estrellas impecable tras el cierre de cada ticket.

### ⏳ Coordinación Avanzada para Staff (`v!time`)
Una herramienta de precisión para coordinaciones críticas:
*   **Timestamps Dinámicos**: Utiliza el formato Unix relativo nativo de Discord (`<t:TIMESTAMP:R>`).
*   **Temporizadores Contextuales**: Permite embeber motivos personalizados (reasons) directamente en la cuenta atrás.
*   **Seguridad por Roles**: Acceso controlado mediante capas de permisos avanzados (`ALTOS_CARGOS`).

### 🛠️ Infraestructura Autónoma (`npm run setup`)
Nuestro motor `setup-server.js` es una pieza maestra de la automatización:
*   **Despliegue Atómico**: Crea toda la jerarquía de categorías, canales y roles en cuestión de segundos.
*   **Enmascaramiento de Permisos**: Calcula y aplica automáticamente complejas jerarquías de permisos de Discord.
*   **Inyección de Identidad**: Instala reglas, FAQs y portales con una imagen de marca coherente y profesional.

---

## 🛠️ ¿Cómo funciona Vertex Hub? (Arquitectura Simple)

Para que cualquier persona pueda entenderlo, así es como Vertex Hub gestiona todo el ecosistema detrás de escena:

```mermaid
graph LR
    A[👤 Usuario] -- "Escribe un comando" --> B(🤖 Bot de Discord)
    B -- "Guarda la información" --> C{📦 Base de Datos}
    C -- "Actualiza" --> D[📊 Pedidos y Tickets]
    B -- "Notifica al equipo" --> E[👨‍💻 Staff]
    F[🌐 Futura Web] -- "Se conecta a" --> C
```

### Explicación Sencilla:
1.  **El Usuario**: Tú o tus clientes interactúan con el bot mediante comandos fáciles (`/tienda`, `/pedido`).
2.  **El Bot (Cerebro)**: Procesa lo que pides, crea los canales necesarios y avisa al equipo de trabajo de forma automática.
3.  **Base de Datos (Memoria)**: Aquí se guarda quién ha comprado, qué ha comprado y en qué estado está su pedido. Es una estructura ligera que no necesita instalaciones complejas.
4.  **Staff (Equipo)**: Reciben alertas instantáneas en canales privados para que puedan atenderte lo más rápido posible.
5.  **Plataforma Web**: En el futuro, la web se conectará a esta misma "memoria" para que puedas ver tus pedidos desde el navegador.

---

## 🖥️ Especificaciones Técnicas (Para Desarrolladores)
*   **Lenguaje**: Node.js (El motor que mueve al bot).
*   **Librería**: Discord.js v14 (La herramienta para conectar con Discord).
*   **Archivador**: Sistema JSON (Una forma rápida y sencilla de guardar datos sin complicaciones).

---

## 🚧 Estado del Desarrollo Web (PROXIMAMENTE)

Actualmente, el equipo de **Vertex Hub** se encuentra desarrollando la plataforma web integral que complementará el ecosistema de Discord:

> [!IMPORTANT]
> **PLATAFORMA WEB EN DESARROLLO**: Estamos trabajando intensamente en el Dashboard Administrativo y la Landing Page oficial.
> - **Catálogo Web Interactivo**: Podrás ver todos los servicios desde tu navegador con una estética premium.
> - **Panel de Control para Clientes**: Gestión de facturas, estado de pedidos y soporte técnico centralizado.
> - **Integración de Pagos Automáticos**: Soporte nativo para PayPal, tarjetas y criptomonedas.
> - **Área de Staff**: Herramientas avanzadas de gestión de proyectos para nuestro equipo.

---

## 📦 Despliegue y Configuración

### 1. Preparación del Entorno
Clona el repositorio e inyecta los siguientes parámetros en tu matriz `.env`:
```env
# Secretos de Autenticación
DISCORD_TOKEN=      # Token de Identidad del Bot
CLIENT_ID=          # Identificador de la Aplicación
GUILD_ID=           # ID del Servidor Principal

# Capas de Permisos
ALTOS_CARGOS=       # Bypass del Rol Administrativo
```

### 2. Pipeline de Implementación
Ejecuta la siguiente secuencia en tu terminal:

```bash
# Inicializar el árbol de dependencias
npm install

# (Opcional) Desplegar estructura atómica del servidor
npm run setup

# Ejecutar el entorno de producción
npm start
```

---

## 🗺️ Hoja de Ruta (Roadmap)
- [x] Matriz Inicial de Comandos (v4.0.0)
- [x] Lógica de Tienda Dinámica (v4.1.0)
- [x] Sistema Interactivo de Tickets/Valoraciones (v4.3.0)
- [x] Timestamps Dinámicos para Staff (v4.5.3)
- [ ] **Integración del Panel Web de Próxima Generación (En progreso)**
- [ ] Pasarela de Pagos Automatizada

---

## 👨‍💻 Autor y Contribuciones
Diseñado e ingenierizado por **Dazorn** para el ecosistema de Vertex Hub. 

> "El código no es solo lógica; es el puente entre una visión y su realidad."

---
*© 2026 Vertex Hub. Todos los derechos reservados.*
