# 🌿 Mr. Green — Agente Multimodal de IA para Huertos Urbanos y Automatización

[![n8n](https://img.shields.io/badge/n8n-Orchestration-FF6C37?style=flat-square&logo=n8n)](https://n8n.io)
[![Supabase](https://img.shields.io/badge/Supabase-Database-3ECF8E?style=flat-square&logo=supabase)](https://supabase.com)
[![Gemini](https://img.shields.io/badge/Google-Gemini%20API-4285F4?style=flat-square&logo=google)](https://deepmind.google/technologies/gemini/)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-Interface-25D366?style=flat-square&logo=whatsapp)](https://whatsapp.com)

> **Un ecosistema automatizado que combina IA multimodal, n8n, Supabase y MCP para diagnóstico de cultivos, memoria contextual y asistencia por WhatsApp.**

---

## 🎯 Visión y Problema que Resuelve

**Mr. Green** es un prototipo de agente digital botánico accesible desde **WhatsApp**. Permite a cualquier usuario enviar texto, notas de voz o fotos de sus plantas para recibir diagnóstico inicial, seguimiento histórico y recomendaciones adaptadas al clima, demostrando cómo orquestar flujos de IA con lógica de verificación antes de responder.

---

## 🛠️ Stack Tecnológico

- **Orquestación:** [n8n](https://n8n.io) — ruteo multimodal, flujos asíncronos e integración de webhooks.
- **Inteligencia Artificial:** Google Gemini 2.0 Flash (visión y audio) + OpenAI GPT-4o (razonamiento y redacción).
- **Base de Datos:** [Supabase](https://supabase.com) (PostgreSQL) — perfiles, inventario de plantas y memoria contextual.
- **Interfaz:** WhatsApp (Evolution API) + landing interactiva (`index.html`, `index.css`, `index.js`).
- **Herramientas:** integración bajo enfoque **MCP (Model Context Protocol)** para APIs externas (clima, búsqueda y ubicación).

---

## 🚀 Capacidades Principales

- **Diagnóstico Visual:** análisis de fotografías para identificar síntomas comunes (plagas, deficiencias, estrés hídrico) y sugerir acciones prácticas.
- **Memoria Contextual:** persistencia de historial por planta en base de datos relacional para hacer seguimiento en conversaciones futuras.
- **Inteligencia Climática:** ajuste de recomendaciones de riego y cuidado según contexto meteorológico.
- **Bucle de Autocorrección:** validación de salidas antes de responder al usuario para reducir inconsistencias y errores de consulta.

---

## 🧬 Arquitectura Técnica

```mermaid
graph TD
    A[WhatsApp User] -->|MIME Data| B[n8n Webhook]
    B --> C{Multimodal Router}
    C -->|Image| D[Gemini Vision Engine]
    C -->|Voice| E[Gemini STT Engine]
    C -->|Text| F[Agent Reasoning Core]
    D --> F
    E --> F
    F --> G[Tool Calling + MCP]
    G --> H[(Supabase Inventory)]
    G --> I[Weather API]
    H --> K[Validation Loop]
    K -->|Validated Response| L[WhatsApp Response]
```

---

## 👤 Autor

**Martín Pestana** — *CRM, MarTech & AI Automation Specialist*  
[LinkedIn](https://www.linkedin.com/in/martinpestanar) · [GitHub](https://github.com/martinpestanar) · [Email](mailto:martinenrique.pe@gmail.com)
