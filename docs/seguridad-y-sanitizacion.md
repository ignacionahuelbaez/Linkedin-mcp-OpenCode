# Seguridad y sanitización

## Principio

La configuración de OpenCode puede compartirse; la sesión de LinkedIn, **no**.
Todo lo que derive de una cuenta real se trata como credencial, aunque tenga
pinta de “solo una cookie” o “solo una captura”.

## Qué nunca va en `opencode.jsonc` ni en este repo

- Contraseña de LinkedIn (ni siquiera “temporalmente”).
- Cookie de sesión (`li_at` u otras), `storageState`, perfiles de navegador.
- Tokens de GitHub u otros servicios en texto plano. Usar sustitución de
  entorno de OpenCode: `"{env:NOMBRE_DE_VARIABLE}"`, y documentar solo el
  **nombre** de la variable.
- Email, nombre completo, URL pública de perfil, IDs de conversación, nombres
  de conexiones o cualquier salida cruda de `get_my_profile`, feed o inbox.
- Rutas absolutas del home (`/home/<usuario>/...`): usar `~/.config/...`,
  `~/.linkedin-mcp/...`.
- Logs con headers, respuestas completas de estado o capturas sin recortar.

## Qué sí puede versionarse

- El ejemplo de configuración con placeholders (`docs/opencode-config.example.jsonc`).
- Descripciones de estados en palabras (“sesión almacenada: sí” en vez del JSON).
- Errores genéricos de herramientas, recortados de rutas e identificadores.
- Esta guía y sus decisiones, sin ningún dato de la cuenta usada para probar.

## Dónde vive cada secreto (fuera del repo)

| Dato | Dónde vive | Cómo tratarlo |
|---|---|---|
| Sesión de LinkedIn | `~/.linkedin-mcp/profile/` y cache de navegadores | Permisos restrictivos; nunca commitear ni subir a la nube pública; borrar el directorio equivale a cerrar sesión localmente. |
| Token de GitHub (si se usa el MCP remoto) | Variable de entorno referenciada como `{env:GITHUB_PERSONAL_ACCESS_TOKEN}` | Nunca pegar el valor en docs ni en `command`/`args`; rotar si se expone. |
| Contraseña / 2FA | Solo en la ventana de login, de corrido y manual | El agente no los recibe: no los pegues en el chat ni en archivos. |

## Checklist de sanitización antes de `git push`

```bash
# Buscar patrones típicos (ajustar a tu caso; no debe devolver secretos reales)
grep -RInE 'ghp_|gho_|github_pat_|li_at|Authorization: Bearer [A-Za-z0-9]|/home/[a-z]+/' . \
  --exclude-dir=.git || echo "sin coincidencias"
```

Y revisión manual: URLs personales, emails, capturas, historial de git
(`git log --all -p` también publica; por eso este repo nace limpio, sin
historial previo que arrastre un archivo de instrucciones con rutas reales).

## Si algo se filtró

1. Revocar/rotar el token expuesto y cerrar sesión de LinkedIn
   (revocar sesiones desde LinkedIn y re-login manual).
2. Borrar el archivo del repo **y reescribir el historial** o crear un repo
   nuevo: borrar en un commit posterior no alcanza.
3. Asumir que cualquier cookie publicada fue robada, aunque se borre rápido.

## Riesgo de plataforma

Automatizar LinkedIn puede contravenir sus condiciones y derivar en
restricciones de la cuenta. Este repo documenta un procedimiento técnico;
no lo recomienda como práctica intensiva. Uso en volumen bajo, cuenta propia,
y ninguna acción de escritura sin aprobación explícita por caso.
