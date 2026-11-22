# Schnellstart — erste Rechnung in drei Schritten

Es gibt zwei Wege zur ersten validen Sandbox-Rechnung. Der erste braucht
keinen Editor und keine Datei, der zweite ist der, den Sie am Ende in Ihr
System einbauen. Beide führen durch dieselbe Pipeline.

## Voraussetzungen

- Ein Factora-Account im **API-Tarif**. Registrierung über die Console:
  `https://console.factora.software/auth/register`. Es gibt **keinen
  befristeten Trial** — **Sandbox-Schlüssel sind dauerhaft kostenlos**, der
  Live-Betrieb wird durch Hinterlegen einer Zahlungsmethode in der Console
  freigeschaltet. Für die Registrierung brauchen Sie eine USt-IdNr.
- Bestätigte E-Mail-Adresse.

> **Basis-URL aller Endpunkte:** `https://console.factora.software/api/v1/`

Zu Preisen und Mengenstaffel siehe [FAQ](https://factora.software/faq/).

---

# Weg A — Quickstart in der Console (empfohlen)

Drei Schritte, kein Code, keine Datei anlegen.

1. **Anmelden** unter `https://console.factora.software/auth/login`.
2. Im Menü **Quickstart** öffnen — direkt:
   `https://console.factora.software/dashboard/quickstart`
3. Der Quickstart legt den **Sandbox-Schlüssel** an, zeigt einen
   **vollständigen Beispiel-Request** samt fertigem `curl`. Den Schlüssel
   fügen Sie in das Feld darunter ein und klicken **„Request prüfen"**;
   die Antwort steht darunter.

Danach haben Sie einen Schlüssel, einen funktionierenden Request und die
Bestätigung, dass die Kette steht. Erst dann lohnt sich der Blick in die
Feldreferenz.

Warum dieser Weg zuerst steht: Der Beispiel-Request der Console ist
vollständig — er trägt jedes Feld, das das Standardprofil `xrechnung`
verlangt. Von Hand zusammengesetzte erste Requests scheitern in der Praxis
fast immer an genau zwei Feldern (`seller_snapshot.contact` und
`invoice_header.buyer_reference`).

---

# Weg B — mit curl

## 1. API-Schlüssel

Schlüssel erstellen Sie in der Console unter
`https://console.factora.software/dashboard/api-keys` (oder Sie nehmen den,
den der Quickstart schon angelegt hat).

- Der Schlüssel beginnt je nach Umgebung mit **`fa_live_`** (Live) bzw.
  **`fa_test_`** (Sandbox). Ältere Schlüssel (`fa_…`) authentifizieren
  weiterhin.
- Sandbox-Schlüssel sind kostenlos und führen `POST /invoices/atomic/` als
  Trockenlauf aus: volle Validierung, ein sichtbar entwertetes PDF als
  Vorschau (kein XML), nichts wird gespeichert — siehe
  [Sandbox & Testing](../reference/sandbox.md).
- Der Klartext wird **genau einmal** angezeigt. Serverseitig liegt kein
  Klartext, nur ein SHA-256-Hash und ein HMAC. Geht der Schlüssel verloren,
  gibt es kein Recovery — neuen erstellen, alten deaktivieren.
- Optional pro Schlüssel: **IP-Whitelist**, **Scopes**, **Ablaufdatum** —
  Details unter [API-Überblick](../reference/api-overview.md#api-schlüssel).

Das Tageslimit beträgt **50.000 Aufrufe / 24 h** je Schlüssel bei **bis zu
20 Schlüsseln** je Konto. Es ist ein Anti-Missbrauchs-Schutz, keine
Preisstufe.

## 2. Authentifizierung

Jeder Aufruf trägt den Schlüssel im `Authorization`-Header als Bearer-Token:

```
Authorization: Bearer fa_test_xxx…
```

## 3. Die erste Rechnung

Ein Aufruf erstellt, validiert und finalisiert die Rechnung und liefert PDF
und XML als Base64 zurück. Der folgende Rumpf ist **vollständig** — er
enthält jedes Feld, das das Standardprofil `xrechnung` verlangt, und lässt
sich unverändert absenden:

```bash
curl -X POST https://console.factora.software/api/v1/invoices/atomic/ \
  -H 'Authorization: Bearer fa_test_xxx…' \
  -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: 9f4b7d92-3e4a-4b1d-9c6f-1234567890ab' \
  -d '{
  "api_mode": "atomic_single_post",
  "invoice_header": {
    "invoice_number": "RE-2026-0001",
    "invoice_date": "2026-05-22",
    "payment_due_date": "2026-06-21",
    "buyer_reference": "PO-2026-001",
    "profile": "xrechnung"
  },
  "seller_snapshot": {
    "name": "Muster GmbH",
    "street": "Hauptstr. 1",
    "zip": "10115",
    "city": "Berlin",
    "vat_id": "DE123456789",
    "iban": "DE21500500009876543210",
    "contact": {
      "name": "E. Musterfrau",
      "phone": "+49 30 1234567",
      "email": "rechnung@muster.example"
    }
  },
  "buyer": {
    "name": "Beispiel AG",
    "street": "Bahnhofstr. 2",
    "zip": "60486",
    "city": "Frankfurt am Main",
    "country": "DE",
    "contact": { "email": "einkauf@beispiel.example" }
  },
  "items": [
    {
      "description": "Beratungsleistung",
      "quantity": "1.000",
      "unit": "C62",
      "unit_price_net": "100.00",
      "vat_rate": "19.00"
    }
  ],
  "validation_totals": {
    "net_amount": "100.00",
    "vat_amount": "19.00",
    "gross_amount": "119.00"
  }
}'
```

Derselbe Rumpf noch einmal einzeln, zum Kopieren in ein Werkzeug Ihrer Wahl:

```json
{
  "api_mode": "atomic_single_post",
  "invoice_header": {
    "invoice_number": "RE-2026-0001",
    "invoice_date": "2026-05-22",
    "payment_due_date": "2026-06-21",
    "buyer_reference": "PO-2026-001",
    "profile": "xrechnung"
  },
  "seller_snapshot": {
    "name": "Muster GmbH",
    "street": "Hauptstr. 1",
    "zip": "10115",
    "city": "Berlin",
    "vat_id": "DE123456789",
    "iban": "DE21500500009876543210",
    "contact": {
      "name": "E. Musterfrau",
      "phone": "+49 30 1234567",
      "email": "rechnung@muster.example"
    }
  },
  "buyer": {
    "name": "Beispiel AG",
    "street": "Bahnhofstr. 2",
    "zip": "60486",
    "city": "Frankfurt am Main",
    "country": "DE",
    "contact": { "email": "einkauf@beispiel.example" }
  },
  "items": [
    {
      "description": "Beratungsleistung",
      "quantity": "1.000",
      "unit": "C62",
      "unit_price_net": "100.00",
      "vat_rate": "19.00"
    }
  ],
  "validation_totals": {
    "net_amount": "100.00",
    "vat_amount": "19.00",
    "gross_amount": "119.00"
  }
}
```

Der Header **`Idempotency-Key`** (UUID, Gültigkeit 48 h) verhindert
Duplikat-Rechnungen: Bei identischem Schlüssel wird die ursprüngliche Antwort
zurückgegeben — sicher für Wiederholungen. Auf `POST /invoices/atomic/` ist
er im **Live-Betrieb Pflicht**; mit einem Sandbox-Schlüssel (nichts wird
gespeichert) läuft der Aufruf auch ohne ihn.

## 4. Antwortstruktur

Alle Antworten folgen derselben Hülle:

```json
{ "valid": true, "data": { }, "errors": [ ], "meta": { } }
```

- **`valid`** — `true` bei Erfolg, `false` im Fehlerfall.
- **`data`** — das Ergebnis (bei Listen ein Array, bei Detail-Aufrufen ein
  Objekt), `null` im Fehlerfall. Die Nutzdaten liegen **immer** hier, nie auf
  oberster Ebene.
- **`errors`** — bei Erfolg leer; im Fehlerfall Einträge mit `code`,
  `severity`, `message` und je nach Fehlerart `field`, `rule`, `bt`,
  `location`.
- **`meta`** — Zusatzinfos (Paginierung, Quota, `sandbox`-Flag).

Im Sandbox-Betrieb ist der Status `200`, `data.id` ist `null`,
`data.status` ist `"sandbox"` und `meta.sandbox` ist `true` — es wird nichts
gespeichert. `data.pdf_base64` ist dann eine sichtbar entwertete Vorschau
(Wasserzeichen), `data.xml_base64` ist immer `null`. Live ist der Status `201`
mit dem XML — und dem Factora-PDF, wenn in der Console unter Branding
„Factora erstellt die Rechnung visuell“ an ist. Ist es aus (Standard für neue
Konten), ist `data.pdf_base64` `null` und `data.invoice` enthält die geprüften
Rechnungsfelder für Ihre eigene Ansicht.

## 5. Weitere Aufrufe

```bash
curl https://console.factora.software/api/v1/invoices/42/pdf/ \
  -H 'Authorization: Bearer fa_live_xxx…' \
  -o invoice-42.pdf
```

Die vollständige Endpunktliste mit Scopes und Sandbox-Eignung steht unter
[Endpoints](../reference/api-endpoints.md), das komplette Feldschema unter
[Atomic Invoice](../reference/atomic-invoice.md) — dort auch, welche Felder
das Profil `xrechnung` zusätzlich verlangt.

## 6. Beispiele je Rechnungsart

Elf fertige Rümpfe liegen unter [`examples/`](examples/). Jeder läuft
**unverändert** mit einem Sandbox-Schlüssel durch (ein Test sendet sie bei jeder
Änderung gegen die Sandbox). Mit `curl -d @datei.json` absenden, nur
Rechnungsnummer und Datum nach Bedarf anpassen:

| Datei | Rechnungsart |
|---|---|
| [`examples/01_standard_380_19.json`](examples/01_standard_380_19.json) | Rechnung 380, 19 % (Kategorie S) |
| [`examples/02_standard_380_7.json`](examples/02_standard_380_7.json) | Rechnung 380, 7 % |
| [`examples/03_steuerfrei_e.json`](examples/03_steuerfrei_e.json) | Steuerfreie Leistung, Kategorie E (mit BT-120/BT-121) |
| [`examples/04_reverse_charge_ae.json`](examples/04_reverse_charge_ae.json) | Reverse Charge § 13b, Kategorie AE |
| [`examples/05_innergemeinschaftlich_k.json`](examples/05_innergemeinschaftlich_k.json) | Innergemeinschaftliche Lieferung, Kategorie K |
| [`examples/06_abschlag_386.json`](examples/06_abschlag_386.json) | Abschlagsrechnung 386 (Profil `en16931`: der TypeCode 386 ist unter `xrechnung` nicht zulässig, BR-DE-17) |
| [`examples/07_schlussrechnung.json`](examples/07_schlussrechnung.json) | Schlussrechnung (`prepaid_amount` Pflicht) |
| [`examples/08_korrektur_384.json`](examples/08_korrektur_384.json) | Korrekturrechnung 384 (Bezug auf die ursprüngliche Rechnung) |
| [`examples/09_minderung_381.json`](examples/09_minderung_381.json) | Korrektur als Minderung 381 |
| [`examples/10_gutschrift_389.json`](examples/10_gutschrift_389.json) | Gutschrift / Self-Billing 389 |
| [`examples/11_kleinunternehmer_19.json`](examples/11_kleinunternehmer_19.json) | Verkäufer ist Kleinunternehmer (§ 19 UStG): Satz 0 %, Kategorie E, nur Befreiungstext |

**Annahme:** Die Beispiele 01–10 setzen einen **regelbesteuerten** Verkäufer voraus (Steuerausweis 19 %/7 %).
Ist Ihr Konto als **Kleinunternehmer** (§ 19 UStG) hinterlegt, lehnt die API sie mit `400` ab
(`TAX_RATE_CONTRADICTS_CATEGORY`): dann Beispiel 11 nehmen — Satz `0.00`, Kategorie `E`, Befreiungstext
„Kleinunternehmer gemäß §19 UStG", **kein** VATEX-Code (BT-121).

Die Beispiele zeigen das Format, keine steuerliche Beratung: Kategorie und
Befreiungsgrund erklären **Sie** (siehe [Steuerlogik](../reference/tax-logic.md)).

---

## Häufige Stolpersteine

- **400 mit `seller_snapshot.contact` oder `invoice_header.buyer_reference`**
  — die beiden häufigsten Ablehnungen überhaupt. Beide Felder sind unter dem
  Standardprofil `xrechnung` Pflicht (BR-DE-6/7 und BR-DE-15). Die
  vollständige Liste steht unter
  [Profilabhängige Pflichtfelder](../reference/atomic-invoice.md#profilabhängige-pflichtfelder).
- **401 Unauthorized** — Header fehlt oder Schlüssel ist falsch, inaktiv oder
  abgelaufen. Exaktes Format prüfen: `Authorization: Bearer fa_…`.
- **403 Forbidden** — Tarif ohne API-Zugang, fehlender Scope, aufrufende IP
  nicht auf der Whitelist, oder ein Sandbox-Schlüssel auf einem nicht
  zugelassenen Endpunkt.
- **429 Too Many Requests** — Tageskontingent des Schlüssels erreicht. Die
  Antwort trägt einen `Retry-After`-Header; siehe
  [Limits](../reference/api-overview.md#limits-throttling).
- **Schlüssel verloren?** Kein Recovery — in der Console einen neuen erstellen
  und den alten deaktivieren.
- **Live noch nicht freigeschaltet?** Sandbox-Schlüssel funktionieren sofort;
  für Live-Schlüssel zuerst in der Console unter *Abrechnung* eine
  Zahlungsmethode hinterlegen.

Vollständige Status- und Fehlercodes:
[API-Überblick](../reference/api-overview.md#fehler--und-antwortstruktur).

Sie binden ein SAP-System an? Siehe [SAP-Anbindung](sap-anbindung.md) (Vorabversion).
