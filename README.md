# Linkedin-mcp-OpenCode

Guía en español para conectar **LinkedIn** con **OpenCode v2.4.3** mediante **MCP**
(Model Context Protocol), en Linux (Fedora), **sin guardar credenciales** en la
configuración y sin automatizar la introducción de la contraseña.

> Proyecto comunitario y no oficial. No está afiliado a LinkedIn, Microsoft ni
> OpenCode. Usar solo con una cuenta propia y bajo tu responsabilidad: la
> automatización puede entrar en conflicto con los términos de uso de LinkedIn
> y derivar en limitaciones de la cuenta. Mantené el uso en volumen bajo.

## Resultado que se busca

```text
✓ github    connected
✓ linkedin  connected
```

Obtenido con:

```bash
opencode mcp list
```

Y, tras la autenticación manual en la ventana del navegador, herramientas de
solo lectura como `get_session_status` y `get_my_profile` devuelven datos de la
cuenta conectada.

## Estructura (cómo se logra)

```text
OpenCode v2.4.3                       (cliente MCP)
  │
  ├─ mcp.servers.github   ── remote ──► MCP remoto ya existente (no se toca)
  │
  └─ mcp.servers.linkedin ── stdio ───► uvx mcp-server-linkedin@latest
                                          │  (proceso local hijo de OpenCode)
                                          ▼
                                      Patchright Chromium
                                      (fork de Playwright, cache local)
                                          │
                                          ▼
                                      linkedin.com
                                      sesión persistida en ~/.linkedin-mcp/
```

Claves de la estructura:

- OpenCode v2 usa `mcp.servers.<nombre>`. No la forma v1 (`mcp.<nombre>`).
- Un servidor `local` es un comando que OpenCode lanza por stdio:
  `command` es un **array** (ejecutable + argumentos).
- El servidor de LinkedIn descarga/gestiona su propio Chromium; no depende de
  que exista Google Chrome del sistema.
- La sesión de LinkedIn queda en el perfil local del servidor
  (`~/.linkedin-mcp/profile/`), **fuera** de `opencode.jsonc`.
- GitHub MCP ya funcionaba como servidor `remote`; se conserva tal cual y se
  agrega `linkedin` al lado, sin reemplazar el objeto anterior.

## Requisitos

- OpenCode **v2.4.3** (verificar con `opencode --version`).
- Linux con sesión gráfica (para la ventana de login) y conexión a internet.
- `uv` / `uvx` instalados (runtime del servidor elegido).
- Navegador: **no** hace falta Google Chrome del sistema para esta ruta
  (ver “Decisiones”).

## Instalación paso a paso

### 1. Instalar `uv`

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
# queda en ~/.local/bin (uv y uvx). Abrir una terminal nueva si hace falta el PATH.
which uvx
```

### 2. Agregar LinkedIn a la configuración global de OpenCode

Archivo: `~/.config/opencode/opencode.jsonc`

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "github": {
        "type": "remote",
        "url": "https://api.githubcopilot.com/mcp/",
        "oauth": false,
        "headers": {
          "Authorization": "Bearer {env:GITHUB_PERSONAL_ACCESS_TOKEN}"
        }
      },
      "linkedin": {
        "type": "local",
        "command": ["uvx", "mcp-server-linkedin@latest"],
        "protocol": "2026-07-28",
        "environment": {
          "LINKEDIN_HEADLESS": "0"
        }
      }
    }
  }
}
```

Ejemplo mínimo (solo LinkedIn) en
[`docs/opencode-config.example.jsonc`](docs/opencode-config.example.jsonc).

Notas campo por campo:

| Campo | Por qué |
|---|---|
| `type: "local"` | El servidor corre como proceso local por stdio, no por HTTP. |
| `command: ["uvx", "mcp-server-linkedin@latest"]` | `uvx` baja y ejecuta el paquete MCP sin instalarlo globalmente. `@latest` sigue los ajustes del servidor frente a cambios de LinkedIn; contrapartida: menor reproducibilidad (ver “Alternativa fijada”). |
| `protocol: "2026-07-28"` | Requerido en OpenCode v2.4.3: sin esto, el handshake falla con un error de protocolo aunque el servidor exista. |
| `environment.LINKEDIN_HEADLESS: "0"` | Fuerza navegador **visible** (headed) para poder hacer el login manual. Sin esto, el login puede quedar invisible/`login_in_progress`. |

Si el entorno gráfico no encuentra `uvx`, reemplazar `"uvx"` por la ruta
absoluta que devuelve `which uvx`.

### 3. Verificar conexión del servidor (no es lo mismo que estar logueado)

```bash
opencode mcp list
```

Debe listar GitHub y LinkedIn como `connected`. Esto solo prueba que OpenCode
habló con el servidor MCP; la sesión de LinkedIn se crea recién en el paso 4.

### 4. Autenticación manual (una sola vez)

1. Desde OpenCode, invocá una herramienta que necesite sesión, por ejemplo
   `tools.linkedin.get_session_status()` y después `tools.linkedin.get_my_profile()`
   (nombres exactos según el catálogo expuesto por el servidor en tu cliente).
2. Se abre una ventana de Chromium (Patchright). Si no la ves, ver
   “Login no visible” más abajo.
3. Iniciá sesión **vos** en LinkedIn dentro de esa ventana: usuario, contraseña,
   2FA y captcha los completás manualmente. El agente no escribe la contraseña
   y nunca la almacena en `opencode.jsonc`.
4. Si el servidor responde que el login sigue en curso, completá el inicio de
   sesión y reintentá la **misma** herramienta unos 30 segundos después.
5. Estado sano de referencia (resumen, no pegues respuestas crudas que puedan
   contener identificadores): sesión almacenada/perfil/cookies en `true` y
   `login` en `idle`.

La sesión persistente vive bajo `~/.linkedin-mcp/` (perfil y cache de
navegadores). Tratala como una credencial: no la commitees, no la compartas.

### 5. Prueba básica de solo lectura

Verificá primero el estado y luego un dato de perfil, sin modificar nada:

```text
tools.linkedin.get_session_status()
tools.linkedin.get_my_profile()
tools.linkedin.get_feed(...)
```

Consultá los parámetros exactos en el esquema de herramientas que tu cliente
expone para este servidor: cambian entre versiones. Las herramientas de
escritura (mensajes, conexiones, reacciones, postulaciones) requieren
aprobación explícita del usuario en cada acción; si un resultado de escritura
queda en duda, verificá primero en LinkedIn antes de reintentar.

## Decisiones tomadas (y alternativas descartadas)

### A. Servidor MCP: `mcp-server-linkedin` en vez de `linkedin-browser-mcp`

La primera opción evaluada fue `linkedin-browser-mcp` (vía
`npx -y linkedin-browser-mcp@latest`). Ese paquete maneja Playwright con
`channel: "chrome"`, es decir exige **Google Chrome del sistema** en la ruta
que Playwright espera (típicamente `/opt/google/chrome/chrome`). En este
entorno Chrome no estaba instalado y la instalación del sistema requería una
contraseña interactiva de `sudo`, no disponible para el agente; extraer Chrome
a `/opt/google` tampoco era viable sin permisos de escritura (y aun ubicado en
el home, Playwright seguía buscando la ruta del sistema).

**Decisión:** usar `mcp-server-linkedin`, que trae su propio Chromium
(Patchright) con cache en `~/.linkedin-mcp/patchright-browsers/`. Elimina la
dependencia de Chrome del sistema a cambio de descargar ~200 MB la primera vez.

> Si en tu máquina ya tenés Google Chrome instalado, `linkedin-browser-mcp`
> sigue siendo una alternativa razonable con
> `"command": ["npx", "-y", "linkedin-browser-mcp@latest"]`. No fue la ruta
> verificada acá; probarla requiere revalidar `opencode mcp list` y el login.

### B. Runtime `uvx` en vez de instalación global

`uvx ...@latest` ejecuta el servidor bajo demanda, sin paso global previo, y
facilita actualizar selectores cuando LinkedIn cambia su HTML. Alternativa
fijada para reproducibilidad: fijar versión, p. ej.
`"uvx", "mcp-server-linkedin@<versión>"`, y revisar el changelog del paquete
antes de actualizar.

### C. Configuración v2 con `protocol`

OpenCode v2.4.3 rechazó la conexión por handshake de protocolo hasta declarar
`"protocol": "2026-07-28"`. Se mantiene explícito para que el error no vuelva.

### D. Navegador visible solo para el login

`LINKEDIN_HEADLESS=0` se usa para ver y completar el login/2FA. Una vez creada
la sesión, podés evaluar modo sin ventana o el flag equivalente de la versión
del servidor (`--no-headless` según upstream), siempre probando que el login
no quede en curso. El upstream documenta equivalentes por flag y por entorno;
verificá la sintaxis en la versión instalada antes de cambiarla.

### E. Sin secretos en `opencode.jsonc`

- Nada de usuario/contraseña de LinkedIn, cookies ni `li_at` en el archivo.
- Los únicos valores sensibles quedan fuera: la sesión en `~/.linkedin-mcp/`
  y, para GitHub, la sustitución `{env:GITHUB_PERSONAL_ACCESS_TOKEN}` que
  OpenCode resuelve desde el entorno (nunca el valor literal).
- Esta documentación se sanitiza: sin emails, nombres de perfil, URLs
  personales, rutas de home absolutas ni respuestas crudas de herramientas.

## Seguridad y límites

- **Cookies/sesión = credencial.** Quien tenga el perfil de `~/.linkedin-mcp/`
  puede actuar como tu cuenta localmente. Permisos restrictivos, sin backups
  públicos, sin subirlo a ningún repo (ver `.gitignore` de este repo).
- **Cierre de sesión:** el servidor upstream ofrece comandos de login/logout
  (`--login` / `--logout`); verificar la ayuda de tu versión con
  `uvx mcp-server-linkedin@latest --help`. Para “apagar” el MCP sin borrar
  nada, usar `"disabled": true` en su entrada de configuración.
- **Acciones de escritura:** mensajes y conexiones actúan en nombre del
  usuario. Solo ejecutarlas con destinatario y texto aprobados; ante duda,
  responder con un borrador en vez de enviar.
- **Disponibilidad:** las herramientas dependen del HTML/API interna que
  LinkedIn expone a tu navegador; pueden romperse sin aviso. Actualizar el
  paquete MCP suele ser la primera acción correctiva.

## Troubleshooting

| Síntoma | Causa probable | Acción |
|---|---|---|
| `connection is serving the 2026-07-28 protocol; ... Set "protocol" ...` | Falta declarar el protocolo en OpenCode v2.4.3 | Agregar `"protocol": "2026-07-28"` a la entrada `linkedin` y reconectar. |
| `Chromium distribution 'chrome' is not found at /opt/google/chrome/chrome` | Ruta de `linkedin-browser-mcp` sin Chrome del sistema | Usar esta ruta (`mcp-server-linkedin`) o instalar Chrome del sistema en la ruta esperada. No insistir con symlinks en `/opt` sin permisos. |
| No veo la ventana de login | Headless, sesión gráfica no heredada, o aún no se invocó una herramienta con sesión | Confirmar `LINKEDIN_HEADLESS=0`, reiniciar/reconectar el MCP, invocar `get_my_profile`; si el agente corre sin escritorio, lanzar la prueba desde una terminal gráfica. |
| `login_in_progress` / “login is still in progress” | Login manual incompleto (2FA/captcha) | Completar el inicio de sesión en la ventana visible y reintentar la misma herramienta ~30 s después. |
| `connected` pero herramientas sin sesión | MCP conectado ≠ LinkedIn autenticado | Revisar `get_session_status` (resumen booleano) y repetir el paso 4. |
| `uvx: command not found` desde OpenCode | PATH de la sesión gráfica sin `~/.local/bin` | Usar la ruta absoluta de `which uvx` en `command`. |
| Sesión vencida o login roto | Cookies rotadas/expiradas | Re-login manual; como último recurso, `--logout` + login según upstream, o rotar el perfil local. |

## Checklist antes de publicar capturas o logs

- [ ] Sin emails, nombres, URLs de perfil ni IDs de conversación.
- [ ] Sin valores de `Authorization`, tokens (`ghp_`, `gho_`, `github_pat_`),
      cookies (`li_at`, etc.) ni contraseñas.
- [ ] Sin rutas `/home/<usuario>/...` (usar `~`).
- [ ] Sin contenido de `~/.linkedin-mcp/` ni de `opencode.jsonc` real si
      contuviera valores resueltos.
- [ ] Respuestas de herramientas resumidas, no pegadas en crudo.

Ver también: [docs/arquitectura-y-decisiones.md](docs/arquitectura-y-decisiones.md)
y [docs/seguridad-y-sanitizacion.md](docs/seguridad-y-sanitizacion.md).

## Licencia

MIT — ver [LICENSE](LICENSE). Este material describe un procedimiento de
configuración; el servidor MCP y LinkedIn se rigen por sus propios términos.
