
# BOT_PalabraNueva (n8n) — Workflow Saneado

Workflow para enviar una palabra en inglés por día vía Telegram, evitando repetir palabras almacenadas en Airtable.

## Cómo importar
1. Descargar `workflow_sanitized.json`.
2. En n8n, **Import workflow** y seleccionar el archivo.
3. Reemplazar los **placeholders** en los nodos correspondientes:

- `<TELEGRAM_CHAT_ID>`: chat ID destino.
- `<TELEGRAM_WEBHOOK_ID>`: webhookId del nodo Telegram (se genera al añadir el trigger/bot).
- `<AIRTABLE_BASE_ID>`: ID de la base.
- `<AIRTABLE_TABLE_ID_PALABRAS_NUEVAS>` y `<AIRTABLE_TABLE_ID_PALABRAS_CONOCIDAS>`: IDs de tablas.
- `<CREDENTIAL_ID>` y `<*_CREDENTIAL_NAME>`: opcional; también podés re-seleccionar la credencial desde el UI de n8n.
- `<AIRTABLE_FORMULA_OR_EMPTY_FOR_ALL>`: usá una fórmula si querés filtrar; para traer todo, dejá vacío.

> Sugerencia de fórmula para traer solo campo Palabra:
> - Usar el nodo **Airtable (Search)** sin `filterByFormula` y quedarte con la columna `Palabra` en un **Function**.

## Estructura de Airtable sugerida
- **Tabla PalabrasNuevas** (o *Aprendidas*): Campos `Palabra` (Texto), `Definición` (Texto largo opcional).
- **Tabla PalabrasConocidas** (o *Rechazadas*): Campos `Palabra`, `Definición` (opcional).

## Credenciales necesarias
- **Telegram Bot API**: Bot Token (configurado en Credenciales de n8n).
- **Airtable**: *Personal Access Token* con acceso a la base/tabla.
- **OpenAI**: API Key (usa el modelo `gpt-4.1-mini` o el que prefieras).

## Notas de privacidad (compartir en público)
- No publiques: `chatId`, `webhookId`, Base/Tabla IDs reales, URLs completas de Airtable, ni nombres internos de credenciales.
- Este JSON ya reemplaza esos valores por placeholders.
- Si hacés capturas de pantalla, tapá esos datos.

## Tip para evitar palabras repetidas
- Asegurate de que el **Agent** reciba una **lista limpia** de palabras ya usadas (lowercase, `trim`, sin duplicados).
- Pedile *case-insensitive* y normalización (singular/plural) al comparar.
- Evitá `filterByFormula: "="` (no filtra); traé todas y filtrá con lógica en n8n o en el prompt/tooling.

## Licencia
Podés compartir este workflow como ejemplo educativo. Evitá subir claves o IDs reales.
