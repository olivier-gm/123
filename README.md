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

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

En Linux / WSL / macOS:

Bash
curl -fsSL https://claude.ai/install.sh | bash
En Windows (PowerShell):

PowerShell
irm https://claude.ai/install.ps1 | iex
Verificación: cierra y reabre la terminal, luego ejecuta claude --version. Debe devolver la versión instalada.

Autenticación
Con suscripción (Pro/Max) o cuenta de consola: ejecuta claude y sigue el enlace de inicio de sesión en el navegador.

Con API Key directa de Anthropic:

Bash
export ANTHROPIC_API_KEY="sk-ant-TU_CLAVE"
Elegir modelo y lanzar el prompt
En un solo comando (modo directo):

Bash
claude --model claude-sonnet-4-5 -p "Explica qué es un deadlock en 3 líneas"
En modo interactivo: ejecuta claude, escribe /model para seleccionar el modelo de la lista y luego escribe tu prompt.


1. Instalar y usar OpenCode por consola
Instalación
Elige el método que prefieras en tu terminal:

Linux / WSL / macOS (script oficial):

Bash
curl -fsSL https://opencode.ai/install | bash
Windows, Linux o macOS (con Node.js / npm):

Bash
npm install -g opencode-ai
Verificación: cierra y reabre la terminal, luego ejecuta opencode --help para confirmar que responde.

Conectar tu proveedor (API Key)
Antes de elegir modelo, vincula al menos un proveedor (Anthropic, OpenAI, Google, OpenRouter, etc.):

Bash
opencode auth login
(También puedes hacerlo desde dentro de la interfaz escribiendo /connect).

Elegir el modelo y lanzar el prompt
Modo interactivo (recomendado para trabajar en un proyecto):

Entra a la carpeta de tu proyecto y abre OpenCode:

Bash
cd /ruta/de/tu/proyecto
opencode
Escribe /models para seleccionar el modelo de tu proveedor.

Escribe tu prompt y presiona Enter.

Modo directo (un solo comando):

Bash
opencode run -m proveedor/modelo "Revisa el archivo app.py y busca posibles bugs"
(Puedes ver los nombres exactos disponibles con opencode models).


1. Si estás en OpenCode (opencode auth login o /connect)
Cuando ejecutes opencode auth login (o /connect dentro de la interfaz), usa las flechas del teclado para seleccionar Anthropic y presiona Enter.

Si te pregunta el método, elige Manually enter API Key (o la opción de clave manual).

Verás un campo que pide la API key: pega tu clave sk-ant-... (en la terminal de Windows/WSL suele ser con clic derecho o Ctrl + Shift + V) y presiona Enter.

Nota: Por seguridad, en muchas terminales los caracteres no se muestran (o salen como asteriscos) mientras pegas; solo presiona Enter después de pegar.

Verificación: Te confirmará que las credenciales se guardaron y, al escribir /models, ya podrás elegir los modelos de Claude.

2. Si estás en Claude Code (claude)
Si quieres usar tu suscripción Max: no tienes que pegar ninguna API key; solo elige la opción de iniciar sesión con tu cuenta de Claude.ai en el navegador.

Si quieres usar tu API key: no se pega dentro del chat de Claude, sino en tu terminal antes de abrirlo:

Linux / WSL / macOS:

Bash
export ANTHROPIC_API_KEY="sk-ant-TU_CLAVE"
Windows (PowerShell):

PowerShell
$env:ANTHROPIC_API_KEY="sk-ant-TU_CLAVE"
Verificación: Al abrir claude y escribir /status, te indicará que estás autenticado mediante API key.
