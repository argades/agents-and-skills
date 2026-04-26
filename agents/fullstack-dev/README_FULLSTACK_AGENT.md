# Guía de uso: Agente Orquestador Fullstack y Skills

Este entorno está preparado para cubrir todo el ciclo de desarrollo de software, desde el análisis hasta el despliegue, usando un agente orquestador y skills especializados.

## ¿Cómo funciona?

- El agente `fullstack-dev` detecta el contexto de tu petición y activa automáticamente el skill adecuado.
- Cada skill aporta buenas prácticas, plantillas y recomendaciones para su dominio (análisis, frontend, backend, seguridad, devops, documentación, testing).
- Puedes invocar skills de forma autom�tica (por contexto) o manual (mencionando el dominio).

---

## Ejemplos de uso por fase

### 1. Análisis y Dise�o
- **Prompt:** "Genera un modelo de dominio para gesti�n de usuarios."
- **Skill activado:** `analysis`

### 2. Desarrollo Frontend
- **Prompt:** "Crea un componente Svelte 5+ para formulario de login."
- **Skill activado:** `svelte5-ui`

### 3. Desarrollo Backend
- **Prompt:** "Implementa un endpoint REST en Rust para crear usuarios."
- **Skill activado:** `rust-backend`

### 4. Integraci�n Desktop
- **Prompt:** "Agrega un comando Tauri para exportar datos a CSV."
- **Skill activado:** `rust-tauri-backend`

### 5. Seguridad
- **Prompt:** "Haz un checklist de seguridad para el backend."
- **Skill activado:** `security`

### 6. DevOps
- **Prompt:** "Diseña un pipeline CI/CD para el proyecto."
- **Skill activado:** `devops`

### 7. Documentaci�n
- **Prompt:** "Genera la documentaci�n t�cnica de la API."
- **Skill activado:** `documentation`

### 8. Testing
- **Prompt:** "Crea pruebas unitarias y de integración para el módulo de usuarios."
- **Skill activado:** `testing`

---

## ¿Cómo extender?
- Si surge un nuevo dominio, crea un nuevo skill en `.github/skills/<dominio>/SKILL.md` y `~/.config/opencode/skills/<dominio>/SKILL.md` y actualiza el agente si es necesario.

## Recursos
- Cada skill tiene recursos y ejemplos en su propio archivo `SKILL.md`.
- Consulta los README de `backend/` y `frontend/` para estructura y convenciones.

---

> Usa prompts claros y menciona el dominio si quieres forzar un skill específico.
> El agente orquestador se encarga del resto.
