# Arquitectura y decisiones

Documento complementario del README. Describe el sistema resultante, las
alternativas evaluadas y los modos de falla observados al conectar LinkedIn
MCP con OpenCode v2.4.3 en Linux. Sin datos personales ni secretos.

## 1. Arquitectura resultante

```text
┌──────────────────────────────────────────────────────────────┐
│ OpenCode v2.4.3 (~/.config/opencode/opencode.jsonc)          │
│                                                              │
│  mcp.servers.github    type=remote ──────────────┐           │
│  mcp.servers.linkedin  type=local  ── stdio ──┐  │           │
└───────────────────────────────────────────────┼──┼───────────┘
                                                │  │
        uvx mcp-server-linkedin@latest ◄────────┘  │
                        │                          │
                        ▼                          ▼
              Patchright Chromium        MCP remoto existente
              perfil: ~/.linkedin-mcp/   (se conserva intacto)
              cache:  ~/.linkedin-mcp/patchright-browsers/
                        │
                        ▼
                   linkedin.com  (sesión iniciada por el usuario)
```

Flujo de una llamada:

1. El modelo pide una herramienta `linkedin.*` expuesta por el servidor.
2. OpenCode la deriva por stdio al proceso `uvx`.
3. El servidor reutiliza o levanta su Chromium persistente y navega LinkedIn.
4. Si no hay sesión válida, abre el navegador visible y espera el login manual.
5. El resultado vuelve como dato estructurado/texto; ningún secreto de sesión
   se escribe en `opencode.jsonc`.

Separación de responsabilidades:

- **OpenCode**: cliente MCP, permisos de herramientas, configuración declarativa.
- **Servidor MCP**: automatización del navegador, selectores, persistencia de sesión.
- **Navegador**: contexto real de LinkedIn (cookies, 2FA, captcha humano).
- **Usuario**: única fuente de credenciales; el agente nunca las ingresa.

## 2. Matriz de decisiones

| Decisión | Elegido | Alternativa | Motivo | Costo aceptado |
|---|---|---|---|---|
| Servidor LinkedIn | `mcp-server-linkedin` (`uvx`) | `linkedin-browser-mcp` (Playwright `channel: "chrome"`) | Esta segunda exige Chrome del sistema en `/opt/google/chrome/chrome`; no estaba y no se podía instalar sin sudo interactivo ni escribir en `/opt`. | Descarga de Chromium propio (~200 MB) y dependencia del cache local. |
| Runtime | `uvx ...@latest` | Instalación global o versión fijada | Arranque simple y selectores actualizados frente a cambios de LinkedIn. | `@latest` es menos reproducible; fijar versión si se necesita determinismo. |
| Forma de config | `mcp.servers.<nombre>` + `type: "local"` + `command` array | Forma v1 `mcp.<nombre>`, `command` string | OpenCode v2 cambió el esquema; el string único se interpreta como ejecutable. | Hay que migrar ejemplos viejos de internet antes de pegarlos. |
| Protocolo | `"protocol": "2026-07-28"` explícito | Omitirlo (`auto`) | v2.4.3 rechazó el handshake sin esa declaración para este servidor. | Si un futuro servidor exige otra cosa, revisar el error de `mcp list`. |
| Visibilidad | `LINKEDIN_HEADLESS=0` | Headless por defecto / flag `--no-headless` | El primer login y cualquier captcha/2FA exigen ventana visible. | Ventana presente durante el login; revisar flags equivalentes por versión. |
| Autenticación | Manual, una vez, en ventana headed | Cookie `li_at` pegada en config/env | Pegar la cookie en un archivo versionable la expone y sobrevive a cambios de contraseña. | Hay que repetir el login si la sesión expira. |
| Alcance | Solo lectura para verificar; escritura con aprobación | Habilitar mutaciones por defecto | Mensajes/conexiones/postulaciones actúan en nombre del usuario. | Cada escritura necesita confirmación explícita. |
| Publicación | Documentación sanitizada | Pegar config/log reales | Config y logs suelen filtrar rutas, usuarios y respuestas crudas. | Ejemplo aparte (`docs/*.example.*`) con placeholders `{env:...}`. |

## 3. Por qué falló la primera opción (sin datos personales)

1. `linkedin-browser-mcp` delega en Playwright con `channel: "chrome"`.
2. Playwright resuelve ese canal a la instalación del sistema
   (`/opt/google/chrome/chrome` en Linux).
3. Sin Chrome del sistema, el error es de lanzamiento del driver, aunque el
   servidor MCP sí responde y `opencode mcp list` lo muestra conectado.
4. Descargar Chromium de Playwright (`npx playwright install chromium`) no
   alcanza, porque el paquete **fuerza** el canal `chrome` en su código:
   ignora el Chromium descargado salvo que se parchec el paquete, lo cual se
   descartó por frágil.

Lección: “MCP conectado” prueba transporte stdio, no que el navegador pueda
arrancar ni que exista sesión. Verificar en capas: `mcp list` → lanzamiento del
navegador → `get_session_status` → herramienta de datos.

## 4. Estados de sesión interpretables (sin volcar respuestas)

El resumen de estado, reducido a lo esencial, distingue:

| Señal | Interpretación |
|---|---|
| `stored/profile/cookies` en `false` | Todavía no hay sesión persistida: corresponde login manual. |
| `login: login_in_progress` | Ventana de login activa o incompleta: completar 2FA/captcha y reintentar. |
| `stored/profile/cookies` en `true`, `login: idle` | Sesión reutilizable: probar `get_my_profile` / `get_feed`. |
| `account_restricted: true` (si apareciera) | LinkedIn marcó la cuenta: detener automatización y resolver en LinkedIn directamente. |

Nunca publicar el JSON completo si incluye identificadores de entorno,
rutas absolutas o IDs internos: alcanza con describir el estado en palabras.

## 5. Mantenimiento

- Actualizar el servidor MCP: cambiar `@latest` resuelve solo en el próximo
  arranque vía `uvx`; para fijar, reemplazar por una versión concreta.
- Ante una sesión rota: re-login manual antes de borrar perfiles.
- Ante “no veo el navegador”: confirmar escritorio gráfico, variable headed
  y que se invocó una herramienta que necesita sesión.
- Ante un cambio mayor de OpenCode: releer su doc de MCP servers de la versión
  instalada; el esquema `mcp.servers` y el campo `protocol` son específicos de v2.

## 6. Fuera de alcance

- Publicar posts, enviar mensajes o postularse como parte de la verificación.
- Esquivar captchas/2FA o automatizar el ingreso de contraseña.
- Usar APIs oficiales de LinkedIn (este procedimiento es automatización de
  navegador con sesión del usuario, no una app aprobada por LinkedIn).
