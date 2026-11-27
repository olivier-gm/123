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




Verificacion despues de aplicar todo
python run_batch.py --lote ./lote --out ./salida.json --repo <tu-repo>
python evaluate_local.py --salida ./salida.json --taxonomia ./lote/taxonomia_anomalias.json
Esperado en practica: 01, 02, 07 BAJO; 03 [contradiccion_aritmetica_dias, incoherencia_temporal]; 04 [discrepancia_identidad, incoherencia_clinica_cie10, incoherencia_temporal]; 05 [alteracion_tipografica_manuscrita]; 06 [credencial_medica_invalida, sello_adulterado_o_incongruente]; 08 [credencial_medica_invalida, incoherencia_clinica_cie10].

Prueba de robustez (debe generar salida.json aunque la clave sea invalida):

OPENROUTER_API_KEY=invalida python run_batch.py --lote ./lote --out /tmp/prueba.json --repo x



PROMPT 6 de 6 — Mañana, con los 5 PDFs faltantes (adjúntalos en este mensaje)
Te adjunto los 5 PDFs que faltaban: lottt_ley_organica_del_trabajo.pdf,
lopcymat_prevencion_condiciones_medio_ambiente.pdf, reglamento_general_ley_seguro_social.pdf,
reglamento_parcial_lottt_tiempo_trabajo.pdf y providencia_inpsasel_comites_salud_laboral.pdf.
NO modifiques el código salvo que yo te lo pida. Haz esta VERIFICACIÓN y repórtala:

1) Para cada PDF nuevo: número de páginas, cuántas tienen texto digital (>= 200 caracteres con pypdf) y
   cuántas son escaneadas. Muéstrame las primeras 40 líneas del texto extraído de cada uno (si es
   escaneado, transcribe tú esas páginas) para ver el formato de los encabezados de artículo.
2) Aplica a ese texto la función segment_document de src/chunker.py (usa ExtractedDocument con el doc_id
   del catálogo) y dime, por documento: cantidad de artículos, primero y último, y la lista de saltos de
   numeración (pares consecutivos cuya diferencia no sea 1). Señala cualquier artículo cuyo texto tenga
   menos de 40 caracteres o más de 8.000.
3) Confirma que existen y muéstrame las primeras 2 líneas de: LOTTT 37, 87, 92, 104, 105, 122, 131, 142,
   143, 173, 184, 190, 192, 422, 425; LOPCYMAT el artículo que define accidente de trabajo (incluye el
   trayecto) y el que obliga a notificar/declarar el accidente.
4) Si hay disposiciones transitorias/finales sin número de artículo, dime a qué artículo quedaron pegadas.
No cambies nada todavía; solo reporta.
Después, en tu máquina (con .env y tu clave):

python run_ingest.py
python -m unittest discover -s tests -v
git add . ; git commit -m "RAG juridico: version final con corpus completo" ; git push origin main
python run_batch.py
Y para la prueba oficial (16 consultas del FTP):

python run_batch.py --preguntas preguntas_prueba.json --salida salida.json
PROMPT 7 (opcional) — Solo si el prompt 6 detecta problemas de segmentación
En la verificación del prompt 6 encontraste estos problemas de segmentación: <PEGA AQUÍ EL REPORTE>.
Corrige ÚNICAMENTE src/chunker.py con el cambio mínimo necesario (por ejemplo, otro formato de encabezado
como "ARTÍCULO 173" en mayúsculas o "Art. 173.-"), sin alterar el comportamiento con los 12 PDFs
anteriores. Vuelve a correr la verificación 2) para los 17 documentos y confirma que CRBV sigue dando
350 artículos (1-350), COT 352 (1-352), LOPT 11, Ley del Seguro Social 8, Decreto 4.414 6, Decreto 4.810 6
y los dos anexos 1 bloque "unico" cada uno. Ejecuta las 11 pruebas unitarias y dame el archivo corregido
completo y su SHA-256.
Referencia: hashes esperados (texto UTF-8 con saltos LF)
Archivo	SHA-256
src/calculos.py	4904d17bd7b2666bb18939d0a601a663d6ddb01b7f0e987dbe65464e77e84952
src/chunker.py	df11399750274ecd3224607fb4484d83bc60bfe232ad1272cdee255acf71fcee
src/validator.py	b758d22703bbb28983dede38d5aa2f6da271eaf7d5a164b48aeb43227998bf11
src/retriever.py	8383ab98f99d03a8fe2c5abe351c4fb4c9e83741bb18c84e777dbc86af896182
src/ingest.py	323156ce7e8e93fb6f7438f5c27f06e2779d6d29a811c7d8f5bdbf7b08a742aa
src/rag_engine.py	2c03da2ee50c74671c73142f5cf81020f31121161c8a1500ef5d620327c582ae
src/config.py	a6538489262dade522989adcf439c02e8d0d3291ac5cc067822fc8bec8137aee
run_batch.py	b485cb8a0e3abdc03f2a688e376b621df367275ad74627a217b738b308825a3e
app.py	fc2c310eae7c373936849d9ece80887647f68016d5c1c277303117d9f368be30
tests/test_calculos_refs.py	69cfb0e089c4523b88453eb5b2bbc77772e27c1ffc854caa6b2a5311292b145e
INFORME.md	c4b41118c1fdff50f9904df06f596a1b245712a5b18e26e3b0184740783c009a
GUIA_EJECUCION.md	68c6aefa84bd02c86e2075088e57975334ac2d316f8ab204b0edbcd160f35b98
.env.example	12288b445bb88e33d3488bf1bf525d97a14a8477ad6ba7928a8f88cb59b78838



