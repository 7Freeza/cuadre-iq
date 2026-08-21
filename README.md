# Cuadre IQ

Extractor, validador y reconciliador local de facturas y comprobantes.

Proyecto 4: el departamento financiero recibe PDFs y fotos con diseños heterogéneos. Cuadre IQ extrae los campos, corre reglas de negocio en Python y deja al operador revisar anomalías antes de aprobar.

La plata la cuadra `validate.py`, no el modelo.

## Capturas

Cola vacía. Arrastrás un PDF o una foto, o los dejás en `inbox/`.

![Cola vacía](docs/screenshots/01-cola-vacia.png)

Revisión: papel al centro, campos extraídos a la derecha, validaciones en rojo cuando no cuadra.

![Revisión de factura](docs/screenshots/02-revision.png)

Asistente local (Ollama). Explica la cola y, en el próximo sprint, dispara el correo por n8n.

![Asistente](docs/screenshots/03-asistente.png)

## Qué cubre este MVP

| Capa del brief | Implementación |
|---|---|
| Extracción PDF / imagen | PDF digital → PyMuPDF (`0` tokens). Foto o scan → RapidOCR (ONNX, CPU). |
| Revisión humana | Cola + papel + inspector. Amarillo = baja confianza. Rojo = la fórmula no cierra. |
| Reglas | `subtotal`, IVA 19 %, total, dígito de NIT, fechas. Aprobar no recalcula. |
| Folder watcher | `backend/app/core/watchdog.py` observa `inbox/` cada 5 s. |
| Persistencia | SQLite en `data/app.db`. El original se guarda en `data/originals/`. |

Gemini queda como hueco opcional (`GEMINI_ENABLED=false`). El producto corre offline.

## Próximo sprint — n8n (por eso existe el asistente)

El asistente no extrae facturas. Es el gancho del **sprint 2**:

1. El operador pide *manda esta factura a contabilidad@…*
2. El backend arma el payload (`to`, `subject`, `path` del PDF original, `document_id`)
3. Un webhook de **n8n** adjunta el original y lo envía (Gmail / SMTP)

Hoy `N8N_WEBHOOK_URL` está vacío y el envío queda en dry-run: el flujo de conversación ya está, falta el workflow. No entra correo IMAP ni hay push a un ERP; eso también va en ese sprint (n8n → Sheets / sistema contable).

## Stack

- UI: Vite 6 + React 19 + TypeScript, `:5173`
- API: FastAPI, `:4005`
- Chat / RAG: Ollama `qwen3.5:0.8b` + `nomic-embed-text`
- OCR: RapidOCR
- PDF: PyMuPDF / pymupdf4llm

## Correr

Hace falta [Ollama](https://ollama.com) con:

```bash
ollama pull qwen3.5:0.8b
ollama pull nomic-embed-text
```

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env

cd ../frontend
npm install

cd ..
npm install
npm run dev
```

Eso levanta Ollama (si no está), API y UI. Abrí http://127.0.0.1:5173

PDF de prueba: `samples/norte.pdf`.

## API

Base: `http://127.0.0.1:4005/api`

`health`, `engine`, `documents`, `jobs`, `queue`, `usage`, `chat`, `chat/email`, `rag/reindex`. Detalle en [`docs/API.md`](docs/API.md).
