# Factora API — Postman

## Die Sammlung für Integratoren (F-AP156)

`factora-api.postman_collection.json` deckt die **ganze Public API v1** ab und
wird aus dem OpenAPI-Schema **erzeugt, nicht von Hand gepflegt**:

```bash
python scripts/build_postman_collection.py          # schreibt Sammlung + Environment
python scripts/build_postman_collection.py --check  # Exit 1, wenn sie vom Schema abweicht
```

Quelle ist `sdk/typescript/openapi.json`. Nach jeder Schema-Änderung neu
erzeugen; `backend/apps/api/tests/test_f_ap156_postman_collection.py` wird rot,
wenn Sammlung und Schema auseinanderlaufen oder ein Key/Token/Host in die
Dateien gerät. Auth ist Bearer `{{api_key}}` auf Sammlungsebene.

**Einrichten:** Sammlung und `factora.postman_environment.template.json` in
Postman importieren, `api_key` mit einem Sandbox-Key (`fa_test_…`) aus der
Console füllen, `Ping` senden. Weitere Variablen (`invoice_id`, `mandant_id`, …)
setzt man nach dem Anlegen der jeweiligen Ressource.

**Beachten:**
- `base_url` ist hier nur der Host (`https://console.factora.software`), der
  Pfad `/api/v1/…` steht in jedem Request. Die E2E-Vorlage unten setzt
  `base_url` dagegen **inklusive** `/api/v1`. Beide Environments nie im selben
  Postman-Workspace gleichzeitig aktiv halten.
- `Eingehende E-Rechnung prüfen` (`/api/v1/inbound/check/`) steht im Schema, ist
  serverseitig aber an `INBOUND_ENABLED` gebunden (Standard aus). Ist die
  Funktion auf dem Zielsystem nicht aktiv, antwortet der Request mit 404.
- Altbestand: `postman/factora_api_collection.json` im Hauptrepo ist die
  frühere, veraltete Handsammlung (App-Login-Ablauf, 17 Requests). Sie wird von
  dieser Sammlung abgelöst und nicht mehr gepflegt; Löschen steht aus.

Die Sammlung unten (E2E Smoke) ist ein Testwerkzeug für das Pre-Push-Gate und
etwas anderes.

---

# Factora API — Postman / Newman E2E (C2 Smoke)

End-to-End-Smoke der **atomic-Invoice-API + KoSIT-Validierung** aus externer
HTTP-Perspektive. Läuft im Pre-Push-Gate (`scripts/precheck.sh`, Stage 3)
headless via Newman.

## Flow (Collection „Factora E2E - C2 Smoke")

1. **1.1** atomic-Rechnung anlegen (maximaler BR-DE-Payload, alle C2-Felder) → `POST {{base_url}}/invoices/atomic/`
2. **1.2** CII/XRechnung-XML holen → `GET {{base_url}}/invoices/{id}/xml/cii/`
   (für die finalisierte Rechnung exakt das gespeicherte XML, B-AP91)
3. **1.3** UBL einer finalisierten Rechnung → `GET {{base_url}}/invoices/{id}/xml/ubl/`
   antwortet **409** mit Envelope (B-AP91: bei der Finalisierung wird nur
   CII + PDF gespeichert; UBL gibt es nur für Entwürfe, und dort nur als
   entwertete Vorschau, B-AP131). Der Schritt prüft
   genau diesen Vertrag.
4. **2.1** CII gegen KoSIT-XRechnung-Validator → `POST {{kosit_url}}/`

Die frühere UBL-Validierung (2.2) ist mit B-AP91 entfallen — ein atomic
angelegtes Dokument ist finalisiert und hat kein UBL. UBL-Konformität gegen
den Peppol-Validator deckt `backend/apps/invoices/tests/integration/test_c2_kosit.py` ab.

## Dateien

| Datei | Zweck | Git |
|---|---|---|
| `factora-e2e.postman_collection.json` | Collection (Requests + Tests) | committed |
| `local.postman_environment.template.json` | Environment-Vorlage mit Platzhaltern | committed |
| `local.postman_environment.json` | Echte Werte inkl. Token | **gitignored — NIEMALS committen** |

## Collection importieren (Postman GUI)

1. Postman → **Import** → `factora-e2e.postman_collection.json`.
2. Postman → **Import** → `local.postman_environment.template.json`, als aktives Environment wählen.
3. Platzhalter ersetzen und **als `local.postman_environment.json` exportieren** (Template nicht überschreiben).

## Environment-Variablen

| Variable | Beispiel | Bedeutung |
|---|---|---|
| `base_url` | `http://localhost:8000/api/v1` | API-Basis inkl. `/api/v1` |
| `api_token` | `fa_…` | Bearer-API-Key (Collection-Level-Auth) |
| `kosit_url` | `http://localhost:8081` | KoSIT-XRechnung-Validator (für CII) |
| `kosit_peppol_url` | `http://localhost:8082` | KoSIT-Peppol-Validator (für UBL) |

> Die KoSIT-Container laufen via `docker compose` (`validator` → 8081,
> `validator-peppol` → 8082). „Valid" = Report-Root mit `valid="true"`.
> Echten Token nie ins Repo — nur in `local.postman_environment.json` (gitignored).

## Newman lokal (headless)

```bash
npm install -g newman

newman run docs/api/postman/factora-e2e.postman_collection.json \
  -e docs/api/postman/local.postman_environment.json \
  --bail
```

## Im Pre-Push-Gate (`scripts/precheck.sh`)

Die Newman-Stage ist **Silent-Skip**, wenn `FACTORA_API_TOKEN` nicht gesetzt
**oder** `newman` nicht installiert ist — der Default-Lauf bricht also nicht.
**Vor Production-Deploy MUSS Newman mindestens einmal lokal grün sein.**

```bash
export FACTORA_API_TOKEN=...   # aktiviert Stage 3 (gleicher Wert wie api_token)
bash scripts/precheck.sh
```
