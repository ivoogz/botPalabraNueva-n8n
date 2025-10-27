
# BOT_PalabraNueva (n8n)

Workflow para enviar una palabra en inglés por día vía Telegram, evitando repetir palabras almacenadas en Airtable.

## Cómo importar
1. Descargar `chabotPalabraNueva-IvánGómez.json`.
2. En n8n, **Import workflow** y seleccionar el archivo.
3. Reemplazar los **placeholders** en los nodos correspondientes:

- `<TELEGRAM_CHAT_ID>`: chat ID destino.
- `<TELEGRAM_WEBHOOK_ID>`: webhookId del nodo Telegram (se genera al añadir el trigger/bot).
- `<AIRTABLE_BASE_ID>`: ID de la base.
- `<AIRTABLE_TABLE_ID_PALABRAS_NUEVAS>` y `<AIRTABLE_TABLE_ID_PALABRAS_CONOCIDAS>`: IDs de tablas.
- `<CREDENTIAL_ID>` y `<*_CREDENTIAL_NAME>`: opcional; también podés re-seleccionar la credencial desde el UI de n8n.
- `<AIRTABLE_FORMULA_OR_EMPTY_FOR_ALL>`: usá una fórmula si querés filtrar; para traer todo, dejá vacío.


## Estructura de Airtable sugerida
- **Tabla PalabrasNuevas** (o *Aprendidas*): Campos `Palabra` (Texto), `Definición` (Texto largo opcional).
- **Tabla PalabrasConocidas** (o *Rechazadas*): Campos `Palabra`, `Definición` (opcional).

## Credenciales necesarias
- **Telegram Bot API**: Bot Token (configurado en Credenciales de n8n).
- **Airtable**: *Personal Access Token* con acceso a la base/tabla.
- **OpenAI**: API Key (usa el modelo `gpt-4.1-mini` o el que prefieras).

## Licencia
Podés compartir este workflow como ejemplo educativo. Evitá subir claves o IDs reales.
