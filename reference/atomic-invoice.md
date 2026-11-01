# Atomic Invoice — vollständiges Feldschema

`POST /api/v1/invoices/atomic/`

Erstellt, finalisiert und prüft eine Rechnung in einem einzigen Aufruf und
liefert das fertige ZUGFeRD-PDF und die XRechnung-XML zurück. Dieses Dokument
listet **jedes Feld** des Payloads mit Typ, Pflicht/Optional, Default,
Format und EN-16931-Bezug (BT-Codes).

Konventionen: Beträge sind Dezimal-Strings (2 Nachkommastellen), Mengen
3 Stellen, Sätze 2 Stellen; Datumsangaben ISO 8601 (`YYYY-MM-DD`).

**Die Pflicht-Spalte hat vier Werte**, und einer davon hängt am Profil:

| Wert | Bedeutung |
|---|---|
| `ja` | fehlt das Feld, kommt ein `400` — unabhängig vom Profil |
| `ja (xrechnung)` | Pflicht nur unter dem **Standardprofil** `xrechnung`; unter `en16931` optional |
| `bedingt` | hängt von einer anderen Angabe ab; die Regel steht unter der Tabelle |
| `nein` | optional, oder es greift der Default aus der Default-Spalte |

„Pflicht" heißt hier immer: **lasse ich es weg, wird der Request abgelehnt.**
Nicht: „die Norm führt es als Muss". Der Unterschied ist praktisch relevant —
`country` etwa ist in beiden Profilen ein Muss-Feld der Norm, trägt bei uns
aber den Default `"DE"` und fehlt deshalb nie. In der Tabelle steht `nein`.

Die Spalten `Pflicht` und `BT` werden von
[`scripts/check_docs_required_fields.py`](../../scripts/check_docs_required_fields.py)
gegen den Serializer und das EN-16931-Register geprüft. Weicht eine Zelle ab,
schlägt der Lauf fehl. Bitte nichts von Hand „korrigieren", ohne das Skript
laufen zu lassen.

## Aufbau des Payloads

<!-- felder:  -->
| Feld | Typ | Pflicht | Default | Bemerkung |
|---|---|---|---|---|
| `api_mode` | string | ja | — | muss `"atomic_single_post"` sein |
| `invoice_header` | Objekt | ja | — | Rechnungskopf (s. u.) |
| `validation_totals` | Objekt | ja | — | Kontrollsummen aus dem Quellsystem |
| `seller_snapshot` | Objekt | bedingt | — | Verkäufer-Stammdaten |
| `mandant_id` | integer | bedingt | — | alternativ: Mandant referenzieren |
| `buyer` | Objekt | ja | — | Käufer/Empfänger |
| `shipping` | Objekt | nein | — | abweichende Lieferadresse |
| `items` | Array | ja | — | min. 1 Position |
| `header_charges` | Array | nein | `[]` | Nachlässe und Zuschläge auf Dokumentebene (BG-20/21), s. u. |
| `attachments` | Array | nein | `[]` | bis 10 Anhänge, max. 15 MB gesamt |
| `extended_fields` | Objekt | nein | `{}` | optionale EN-16931-Zusatzfelder |

`bedingt` heißt hier: **genau eines** von `seller_snapshot` oder `mandant_id`
ist anzugeben — beide oder keines wird abgelehnt. Bei `mandant_id` werden die
Verkäuferdaten automatisch aus dem Mandanten gesetzt und dort erneut geprüft;
die Pflichtfelder aus dem Abschnitt *Verkäufer* gelten dann für die
Stammdaten des Mandanten.

## Profilabhängige Pflichtfelder

`invoice_header.profile` entscheidet, **welche Felder Pflicht sind**. Wird das
Feld weggelassen, gilt `xrechnung` — der deutsche CIUS mit den nationalen
BR-DE-Regeln. Unter `en16931` gilt nur das europäische Kernmodell, und sieben
Felder fallen weg.

Das ist der häufigste Grund für einen abgelehnten ersten Request: Der Aufrufer
liest „nein" in einer Spalte, die für das andere Profil gilt.

**Nur unter `xrechnung` Pflicht (7 Felder):**

| BT | Feld im Payload | Warum |
|---|---|---|
| BT-10 | `invoice_header.buyer_reference` | BR-DE-15; bei B2G steht hier die Leitweg-ID |
| BT-37 | `seller_snapshot.city` | BR-DE-4 |
| BT-38 | `seller_snapshot.zip` | BR-DE-3 |
| BT-42 | `seller_snapshot.contact.phone` | BR-DE-6 |
| BT-43 | `seller_snapshot.contact.email` | BR-DE-7 |
| BT-52 | `buyer.city` | BR-DE-9 |
| BT-53 | `buyer.zip` | BR-DE-8 |

`seller_snapshot.contact` als Ganzes ist damit unter `xrechnung` ebenfalls
Pflicht — wer das Objekt weglässt, lässt BT-42 und BT-43 mit weg.

**Zusätzlich unter `xrechnung`: die elektronische Adresse des Käufers (BT-49).**
Sie hat zwei Träger, einer genügt: entweder eine **deutsche** USt-IdNr. in
`buyer.vat_id` oder eine `buyer.contact.email`. Fehlen beide, lautet die
Antwort:

```json
{ "field": "buyer.contact.email",
  "message": "Käufer ohne elektronische Adresse (BT-49, BR-63): entweder eine deutsche USt-IdNr. in 'vat_id' oder eine 'contact.email' angeben. Pflicht nur unter Profil 'xrechnung'." }
```

**In beiden Profilen Pflicht** sind Rechnungsnummer und -datum (BT-1/BT-2),
Verkäufer- und Käufername (BT-27/BT-44), die Kontrollsummen und mindestens
eine Position mit Bezeichnung, Menge, Einheit, Nettopreis und Steuersatz.

**Nicht in dieser Liste, obwohl die Norm sie fordert:** `invoice_type` (BT-3),
`currency` (BT-5), `payment_means_code` (BT-81) und beide `country`-Felder
(BT-40/BT-55). Sie tragen Defaults (`"380"`, `"EUR"`, `"58"`, `"DE"`) und
fehlen deshalb nie. Und BT-41 (Ansprechpartner-Name) verlangen wir nicht: der
Writer setzt dort den Verkäufernamen ein, wenn nichts kommt — KoSIT-geprüft in
`test_seller_contact_name_is_covered_by_the_writer_fallback`.

Wer bewusst ohne die deutschen Zusatzregeln arbeiten will, setzt
`"profile": "en16931"` im `invoice_header`. Das Ausgabeformat ändert sich
dadurch nicht; das aufgelöste Profil steht immer in der Antwort.

## Rechnungskopf — `invoice_header`

<!-- felder: invoice_header -->
| Feld | Typ | Pflicht | Default | BT | Bemerkung |
|---|---|---|---|---|---|
| `invoice_number` | string(50) | ja | — | BT-1 | Rechnungsnummer |
| `invoice_type` | string(20) | nein | `"380"` | BT-3 | 380 Rechnung, 381 Korrektur als Minderung, 384 Korrekturrechnung, 386 Abschlag, 389 Gutschrift/Self-Billing, oder internes Kürzel (`schlussrechnung`, `abschlag_kumuliert`, …). Unbekannte Werte → `400`, nie still 380 |
| `profile` | string | nein | `"xrechnung"` | — | **entscheidet die Pflichtmenge** — `xrechnung` (deutscher CIUS inkl. BR-DE) oder `en16931` (europäisches Kernmodell); siehe [Profilabhängige Pflichtfelder](#profilabhängige-pflichtfelder) |
| `invoice_date` | date | ja | — | BT-2 | Rechnungsdatum |
| `delivery_date` | date | nein | — | BT-72 | Liefer-/Leistungsdatum (erscheint im PDF als „Lieferdatum"). Ohne Datum und ohne Leistungszeitraum steht das Rechnungsdatum als Leistungsdatum im Dokument, `meta.warnings` meldet `DELIVERY_DATE_ASSUMED`; mit Leistungszeitraum entfällt BT-72 |
| `retention_notice_required` | bool | nein | `false` | BG-1 | Hinweis auf die Aufbewahrungspflicht des Leistungsempfängers (§ 14 Abs. 4 Nr. 9, § 14b UStG) in Notiz und PDF |
| `billing_start_date` | date | nein | — | BT-73 | Abrechnungszeitraum Beginn |
| `billing_end_date` | date | nein | — | BT-74 | Ende (≥ Beginn) |
| `currency` | string(3) | nein | `"EUR"` | BT-5 | ISO 4217 |
| `order_reference` | string | nein | `""` | BT-13 | Bestellnummer |
| `buyer_reference` | string | ja (xrechnung) | `""` | BT-10 | Käufer-Referenz (Leitweg-ID bei B2G) |
| `payment_due_date` | date | nein | — | BT-9 | Fälligkeitsdatum |
| `payment_terms` | string | nein | `""` | BT-20 | Zahlungsbedingungen (Freitext) |
| `payment_means_code` | string(4) | nein | `"58"` | BT-81 | UNCL 4461 (30 Überweisung, 58 SEPA, 49 Lastschrift …) |
| `prepaid_amount` | decimal | nein | — | BT-113 | Bereits gezahlter Betrag (≤ Brutto); BT-115 = Brutto − BT-113. **Pflicht bei `schlussrechnung`** (Summe der Teilentgelte, `0` wenn keine) — Details je Teilentgelt mit Entgelt und Steuer in `notes` (BT-22, BMF 15.10.2026 Rn. 3) |
| `tax_point_date` | date | nein | — | BT-7 | Steuerstichtag (alternativ zu BT-8) |
| `tax_point_date_code` | string(4) | nein | `""` | BT-8 | UNTDID 2475 (5/29/72) |
| `contract_reference` | string | nein | `""` | BT-12 | Vertragsnummer |
| `project_reference` | string | nein | `""` | BT-11 | Projektreferenz |
| `accounting_cost_code` | string | nein | `""` | BT-19 | Kostenstelle des Käufers |
| `customization_id` | string | nein | `""` | BT-24 | CustomizationID überschreiben (leer = XRechnung-Default) |
| `notes` | string | nein | `""` | BT-22 | Rechnungshinweis; bei einer Schlussrechnung die Aufstellung der Teilentgelte. Erscheint unverändert im PDF |
| `note_subject_code` | string(10) | nein | `""` | BT-21 | Hinweis-Code (UNTDID 4451) |
| `sales_order_reference` | string(100) | nein | `""` | BT-14 | Auftragsnummer des Verkäufers |
| `receiving_advice_reference` | string(100) | nein | `""` | BT-15 | Wareneingangsmeldung |
| `tender_lot_reference` | string(100) | nein | `""` | BT-17 | Vergabe-/Los-Referenz |
| `invoiced_object_id` | string(100) | nein | `""` | BT-18 | Objektkennung |
| `remittance_information` | string(140) | nein | `""` | BT-83 | Verwendungszweck (SEPA: ≤140) |
| `payment_means_text` | string(255) | nein | `""` | BT-82 | Zahlungsart (Freitext) |
| `payment_account_name` | string(255) | nein | `""` | BT-85 | Kontoinhaber |
| `payee_name` | string(255) | nein | `""` | BT-59 | abweichender Zahlungsempfänger (BG-10) |
| `payee_identifier` | string(64) | nein | `""` | BT-60 | Kennung des Zahlungsempfängers |
| `payee_legal_id` | string(64) | nein | `""` | BT-61 | Registernummer des Zahlungsempfängers |
| `card_pan` | string(32) | nein | `""` | BT-87 | nur letzte 4–6 Stellen |
| `card_holder` | string(255) | nein | `""` | BT-88 | Karteninhaber |
| `mandate_reference` | string(64) | nein | `""` | BT-89 | SEPA-Mandatsreferenz |
| `creditor_reference` | string(64) | nein | `""` | BT-90 | Gläubiger-ID |
| `debited_account` | string(34) | nein | `""` | BT-91 | IBAN des belasteten Kontos |
| `parent_invoice` | integer | nein | — | BT-25 | Bezugsrechnung in Factora (BT-25/26); bei 381/384 Pflicht, wenn keine Freitext-Referenz |
| `preceding_invoice_number` | string(50) | nein | `""` | BT-25 | Nummer der berichtigten Rechnung außerhalb von Factora; nur mit `preceding_invoice_date`, nie neben `parent_invoice` |
| `preceding_invoice_date` | date | nein | — | BT-26 | Datum der berichtigten Rechnung außerhalb von Factora |
| `vat_accounting_currency` | string(3) | nein | `""` | BT-6 | abweichende USt-Währung |
| `tax_amount_accounting` | decimal | nein | — | BT-111 | USt in Buchungswährung (Pflicht, wenn BT-6 gesetzt) |
| `rounding_amount` | decimal | nein | — | BT-114 | Rundungsbetrag |

## Kontrollsummen — `validation_totals`

<!-- felder: validation_totals -->
| Feld | Typ | Pflicht | Bemerkung |
|---|---|---|---|
| `net_amount` | decimal | ja | Summe der Netto-Positionsbeträge − Nachlässe + Zuschläge auf Dokumentebene |
| `vat_amount` | decimal | ja | Gesamte USt |
| `gross_amount` | decimal | ja | Brutto (Netto + USt) |

Der Server berechnet die Summen aus den Positionen und den Nachlässen und
Zuschlägen auf Dokumentebene (`header_charges`) neu und vergleicht sie
mit diesen Werten. Vorab berechnen lassen sie sich mit
`POST /api/v1/invoices/preview/` — dieselben `items` (mit
`tax_category_code`) und dieselben `header_charges`, ohne Speicherung. **Toleranz: 0,02 € je Feld** (netto, USt., brutto), absolut
gerechnet. Darüber wird die Anfrage mit **HTTP 400** abgelehnt; die Meldung
nennt den berechneten und den gesendeten Wert.

Innerhalb der Toleranz wird der Beleg angenommen, und es gelten die **vom
Server berechneten** Summen — nicht die gesendeten. Weichen beide voneinander
ab, weist die Antwort das in `meta.totals_adjusted` aus, damit die Differenz
nachvollziehbar dokumentiert werden kann:

```json
"meta": {
  "totals_adjusted": {
    "tolerance": "0.02",
    "fields": {
      "vat_amount":   { "sent": "0.47", "used": "0.48", "delta": "0.01" },
      "gross_amount": { "sent": "2.97", "used": "2.98", "delta": "0.01" }
    }
  }
}
```

`delta` ist `used - sent`. Stimmen die Summen auf den Cent überein, fehlt der
Schlüssel `totals_adjusted` ganz. Der häufigste Grund für eine Differenz ist
eine andere Rundungsregel im Quellsystem: Factora rundet kaufmännisch je
Position auf zwei Nachkommastellen und summiert danach.

## Verkäufer — `seller_snapshot`

<!-- felder: seller_snapshot -->
| Feld | Typ | Pflicht | Default | BT | Bemerkung |
|---|---|---|---|---|---|
| `name` | string(255) | ja | — | BT-27 | Firmenname |
| `street` | string(255) | nein | — | BT-35 | Straße |
| `zip` | string(20) | ja (xrechnung) | — | BT-38 | PLZ |
| `city` | string(255) | ja (xrechnung) | — | BT-37 | Ort |
| `country` | string(2) | nein | `"DE"` | BT-40 | ISO 3166-1 |
| `country_subdivision` | string(100) | nein | `""` | BT-39 | Bundesland/Region |
| `address_line2` | string(255) | nein | `""` | BT-36 | Adresszusatz |
| `address_line3` | string(255) | nein | `""` | BT-162 | Adresszusatz |
| `vat_id` | string | nein | `""` | BT-31 | USt-IdNr. |
| `tax_number` | string | nein | `""` | BT-32 | Steuernummer |
| `gln` | string | nein | `""` | — | GLN (13 Stellen, GS1-Prüfziffer) |
| `identifier` | string(64) | nein | `""` | BT-29 | weitere Verkäuferkennung |
| `trading_name` | string(255) | nein | `""` | BT-28 | Handelsname |
| `legal_registration_id` | string(64) | nein | `""` | BT-30 | Handelsregisternummer |
| `additional_legal_info` | string(255) | nein | `""` | BT-33 | rechtliche Zusatzinfo |
| `iban` | string | nein | `""` | BT-84 | Zahlungs-IBAN |
| `bic` | string | nein | `""` | BT-86 | BIC/SWIFT |
| `contact` | Objekt | ja (xrechnung) | — | BG-6 | Ansprechpartner (s. u.) |
| `tax_representative` | Objekt | nein | — | BG-11/12 | steuerlicher Vertreter (s. u.) |
| `tax_registrations` | Liste | nein | `[]` | — | Registrierungen außerhalb des Sitzlandes (s. u.) |

### Ansprechpartner — `contact`

<!-- felder: seller_snapshot.contact -->
| Feld | Typ | Pflicht | Bemerkung |
|---|---|---|---|
| `name` | string(255) | nein | Kontaktperson |
| `phone` | string(50) | ja (xrechnung) | Telefon |
| `email` | string(255) | ja (xrechnung) | E-Mail |

### Steuerlicher Vertreter — `tax_representative` (BG-11/12)

Alle Felder optional; wird `name` gesetzt, werden `vat_id` und `country`
zu Pflichtangaben.

| Feld | Typ | BT | Bemerkung |
|---|---|---|---|
| `name` | string(255) | BT-62 | Name des Vertreters |
| `vat_id` | string(64) | BT-63 | USt-IdNr. des Vertreters |
| `street` | string(255) | BT-64 | Straße |
| `address_line2` | string(255) | BT-65 | Adresszusatz |
| `address_line3` | string(255) | BT-164 | Adresszusatz |
| `zip` | string(20) | BT-67 | PLZ |
| `city` | string(255) | BT-66 | Ort |
| `country_subdivision` | string(100) | BT-68 | Region |
| `country` | string(2) | BT-69 | Land |

### Registrierungen im Ausland — `tax_registrations`

Maßgeblich für den **Steuersatz** ist der Ort der Leistung, nicht der Sitz
des Verkäufers. Erbringt ein deutsches Unternehmen eine Inlandleistung in der
Schweiz, ist es dort mehrwertsteuerpflichtig und weist **8,10 %** aus — ein
Satz, den wir gegen Ihr Sitzland sonst ablehnen würden.

Damit wir das auseinanderhalten können, erklären Sie die Registrierung:

```json
"seller_snapshot": {
  "country": "DE",
  "tax_registrations": [
    { "country": "CH", "number": "CHE-123.456.789 MWST" }
  ]
}
```

| Feld | Typ | Bemerkung |
|---|---|---|
| `country` | string(2) | ISO-3166-1-alpha-2 des Landes der Registrierung |
| `number` | string(64) | die dortige Steuer-/MWST-Nummer |

**Damit ein fremder Satz akzeptiert wird, müssen drei Dinge zusammenkommen:**

1. `shipping.country` nennt den Leistungsort (BT-80),
2. für dieses Land liegt hier eine Registrierung,
3. wir halten für dieses Land Steuersätze.

Fehlt eines davon, gelten weiter die Sätze Ihres Sitzlandes. Das ist Absicht:
eine Lieferung in die Schweiz ist im Regelfall eine **steuerfreie Ausfuhr mit
0 %**, und ohne die Registrierung ließe sich 8,10 % nicht von einem
Tippfehler unterscheiden.

Die Sätze Ihres Sitzlandes bleiben zusätzlich gültig — eine Rechnung darf
beides tragen.

**Wir prüfen die Nummer nicht.** Für Drittländer gibt es keinen Prüfdienst
wie VIES; die Angabe ist Ihre Erklärung, so wie `supply_type` eine Erklärung
ist. Hinterlegt werden kann sie auch am Mandanten (`seller_data`), dann gilt
sie für jede Rechnung dieses Mandanten.

Heute hinterlegte Sätze außerhalb der EU: **Schweiz** — 8,10 % / 2,6 % /
3,8 %, gültig seit dem 1. Januar 2024. Weitere Länder nehmen wir auf, wenn
sie gebraucht werden.

## Käufer — `buyer`

<!-- felder: buyer -->
| Feld | Typ | Pflicht | Default | BT | Bemerkung |
|---|---|---|---|---|---|
| `name` | string(255) | ja | — | BT-44 | Firmenname |
| `street` | string(255) | nein | — | BT-50 | Straße |
| `zip` | string(20) | ja (xrechnung) | — | BT-53 | PLZ |
| `city` | string(255) | ja (xrechnung) | — | BT-52 | Ort |
| `country` | string(2) | nein | `"DE"` | BT-55 | ISO 3166-1 |
| `country_subdivision` | string(100) | nein | `""` | BT-54 | Bundesland/Region |
| `address_line2` | string(255) | nein | `""` | BT-51 | Adresszusatz |
| `address_line3` | string(255) | nein | `""` | BT-163 | Adresszusatz |
| `vat_id` | string | bedingt | `""` | BT-48 | USt-IdNr. (Pflicht bei AE/K) |
| `gln` | string | nein | `""` | BT-44 | GLN (13 Stellen, GS1-Prüfziffer) |
| `identifier` | string(64) | nein | `""` | BT-46 | weitere Käuferkennung |
| `debitor_number` | string(20) | nein | `""` | — | DATEV-Debitorennummer (nur Export, nicht im XML) |
| `customer_number` | string(50) | nein | `""` | — | Ihre eigene Kundennummer (siehe unten; nur PDF, nicht im XML) |
| `branch_id` | string | nein | `""` | — | Filial-/Standortkennung |
| `trading_name` | string(255) | nein | `""` | BT-45 | Handelsname |
| `legal_registration_id` | string(64) | nein | `""` | BT-47 | Handelsregisternummer |
| `contact` | Objekt | nein | — | BG-9 | Ansprechpartner (wie oben) |

### Kundennummer — `buyer.customer_number`

Die Nummer, unter der der Käufer in **Ihrem** System geführt wird. Sie
erscheint auf dem PDF als „Kundennummer" und steht nicht im XML (EN 16931
kennt dafür kein Feld — für eine Käuferkennung im XML nutzen Sie `gln`
(BT-44) oder `identifier` (BT-46)).

Die Nummer ist zugleich die **Identität des Kunden**: Rechnungen mit
derselben Kundennummer landen auf demselben Kundendatensatz, auch wenn
sich der Firmenname zwischenzeitlich geändert hat. Umgekehrt gilt: ändern
Sie die Nummer eines bestehenden Kunden, übernehmen wir das — bereits
ausgestellte Rechnungen behalten die Nummer, die zum Zeitpunkt der
Ausstellung galt.

Eindeutig ist sie **je Mandant**: zwei Mandanten dürfen dieselbe Nummer
vergeben, innerhalb eines Mandanten bezeichnet sie genau einen Kunden.

Lassen Sie das Feld weg, vergibt Factora weiterhin selbst eine Nummer aus
dem Firmennamen (`API-…`). Schicken Sie die Nummer für einen Käufer, den
wir bereits unter einer solchen `API-…`-Nummer führen, ersetzt Ihre Nummer
die generierte — es entsteht kein zweiter Datensatz.

## Lieferadresse — `shipping` (BG-13/15)

Optional; fehlt sie, gilt die Käuferadresse. Wird sie angegeben, sind
`name`, `street`, `zip`, `city` Pflicht.

<!-- felder: shipping -->
| Feld | Typ | Pflicht | Default | BT |
|---|---|---|---|---|
| `name` | string(255) | ja | — | BT-70 |
| `street` | string(255) | ja | — | BT-75 |
| `zip` | string(20) | ja | — | BT-78 |
| `city` | string(255) | ja | — | BT-77 |
| `country` | string(2) | nein | `"DE"` | BT-80 |
| `country_subdivision` | string(100) | nein | `""` | BT-79 |
| `address_line2` | string(255) | nein | `""` | BT-76 |
| `address_line3` | string(255) | nein | `""` | BT-165 |
| `gln` | string | nein | `""` | BT-71 |

## Positionen — `items[]`

Pflichtfelder je Position: `description`, `quantity`, `unit`,
`unit_price_net`, `vat_rate`.

<!-- felder: items[] -->
| Feld | Typ | Pflicht | Default | BT | Bemerkung |
|---|---|---|---|---|---|
| `description` | string(500) | ja | — | BT-153 | Bezeichnung |
| `quantity` | decimal(…,3) | ja | — | BT-129 | Menge |
| `unit` | string(10) | ja | — | BT-130 | Einheit (UN/ECE Rec 20: HUR Stunde, KGM kg, H87 oder C62 Stück …). `STK` wird mit 400 abgelehnt (bedeutet dort „Zigarette“) |
| `unit_price_net` | decimal | ja | — | BT-146 | Nettoeinzelpreis |
| `vat_rate` | decimal(5,2) | ja | — | BT-152 | Steuersatz in % (19.00 / 7.00 / 0.00) |
| `supply_type` | string | nein | `null` | — | `goods` oder `service`. `goods` ermöglicht mit Lieferangaben die Ableitung von `K` bzw. `G` — siehe [Steuerlogik](tax-logic.md) |
| `tax_category_code` | string | nein | `""` | BT-151 | Kategorie (S/AA/Z/E/AE/K/G/O) — siehe [Steuerlogik](tax-logic.md) |
| `tax_exemption_reason_code` | string | nein | `""` | BT-121 | VATEX-Code (Pflicht bei Befreiung) |
| `tax_exemption_reason_text` | string | nein | `""` | BT-120 | Befreiungstext |
| `sku` | string(50) | nein | `""` | BT-155 | Artikelnummer Verkäufer |
| `gtin` | string | nein | `""` | BT-157 | GTIN (13/14 Stellen, GS1-Prüfziffer) |
| `buyer_item_id` | string(100) | nein | `""` | BT-156 | Artikelnummer Käufer |
| `discount_percent` | decimal(5,2) | nein | — | BT-138 | Rabatt in % |
| `discount_amount` | decimal | nein | — | BT-136 | Rabatt absolut |
| `discount_base_amount` | decimal | nein | — | BT-137 | Rabatt-Basis |
| `discount_reason` | string | nein | `""` | BT-139 | Rabattgrund (Freitext) |
| `discount_reason_code` | string(16) | nein | `""` | BT-140 | Rabattgrund-Code (UNTDID 5189) |
| `charge_amount` | decimal | nein | — | BT-141 | Zuschlag absolut (BG-28) |
| `charge_base_amount` | decimal | nein | — | BT-142 | Zuschlag-Basis |
| `charge_percent` | decimal(5,2) | nein | — | BT-143 | Zuschlag in % |
| `charge_reason` | string(255) | nein | `""` | BT-144 | Zuschlagsgrund |
| `charge_reason_code` | string(16) | nein | `""` | BT-145 | Zuschlagsgrund-Code (UNTDID 7161) |
| `period_start` | date | nein | — | BT-134 | Leistungszeitraum Beginn |
| `period_end` | date | nein | — | BT-135 | Leistungszeitraum Ende |
| `line_note` | string(1000) | nein | `""` | BT-127 | Positionshinweis |
| `object_identifier` | string(200) | nein | `""` | BT-128 | Objektkennung |
| `order_line_reference` | string(50) | nein | `""` | BT-132 | Bestellpositions-Referenz |
| `line_accounting_cost` | string(200) | nein | `""` | BT-133 | Kostenstelle (Position) |
| `item_description` | string(1000) | nein | `""` | BT-154 | erweiterte Beschreibung |
| `classification_code` | string(100) | nein | `""` | BT-158 | Klassifizierung (z. B. eCl@ss) |
| `classification_scheme` | string(10) | nein | `""` | BT-158-1 | Klassifizierungsschema (UNCL 7143) |
| `country_of_origin` | string(2) | nein | `""` | BT-159 | Ursprungsland |
| `attribute_name` | string(200) | nein | `""` | BT-160 | Merkmalsname |
| `attribute_value` | string(200) | nein | `""` | BT-161 | Merkmalswert |
| `gross_price` | decimal | nein | — | BT-148 | Bruttoeinzelpreis vor Positionsrabatt |
| `price_discount` | decimal | nein | — | BT-147 | Preisnachlass (Brutto − Netto) |
| `price_base_quantity` | decimal(…,3) | nein | — | BT-149 | Preisbasis-Menge: der Preis gilt je Basismenge, das Positionsnetto ist Menge × Preis / Basismenge (z. B. 1000 Stück zu 2,50 € je 100 = 25,00 €). Nicht negativ |
| `price_base_quantity_unit` | string(3) | nein | `""` | BT-150 | Einheit der Preisbasis |

## Nachlässe und Zuschläge auf Dokumentebene — `header_charges[]` (BG-20/21)

Ein Nachlass auf die ganze Rechnung (z. B. 5 % Objektrabatt) oder ein
Zuschlag (Fracht, Verpackung), der keiner Position zugeordnet ist. Dieselbe
Form wie bei `POST /api/v1/invoices/convert/`.

<!-- felder: header_charges[] -->
| Feld | Typ | Pflicht | Default | BT | Bemerkung |
|---|---|---|---|---|---|
| `is_charge` | boolean | nein | `false` | — | `false` = Nachlass (BG-20), `true` = Zuschlag (BG-21) |
| `amount` | decimal(…,2) | ja | — | BT-92 | Betrag, immer positiv (Zuschlag: BT-99). Wird **nie** aus Basis × Prozentsatz berechnet |
| `base_amount` | decimal(…,2) | nein | — | BT-93 | Basisbetrag (Zuschlag: BT-100). Pflicht, sobald `percentage` gesendet wird |
| `percentage` | decimal(…,2) | nein | — | BT-94 | Prozentsatz (Zuschlag: BT-101) |
| `reason_text` | string(255) | bedingt | `""` | BT-97 | Grund (Zuschlag: BT-104). Grund **oder** Grund-Code ist Pflicht (BR-33 / BR-38) |
| `reason_code` | string(16) | bedingt | `""` | BT-98 | Grund-Code, UNTDID 5189 für Nachlässe bzw. 7161 für Zuschläge (BT-105) |
| `vat_category_code` | string | ja | — | BT-95 | USt-Kategorie: `S`, `Z`, `E`, `AE`, `K`, `G`, `O` (Zuschlag: BT-102) |
| `vat_rate` | decimal(5,2) | ja | — | BT-96 | USt-Satz in Prozent (Zuschlag: BT-103) |
| `tax_exemption_reason_code` | string(16) | nein | `""` | — | VATEX-Befreiungsgrund (BT-121) für die Aufschlüsselung dieser Kategorie |
| `tax_exemption_reason_text` | string(500) | nein | `""` | — | Befreiungsgrund als Text (BT-120) |

**Kategorie und Satz geben Sie an — Factora leitet sie nicht ab.** Sie müssen
zueinander passen: `S` mit einem Satz über 0 %, `Z`, `E`, `AE`, `K`, `G` und
`O` mit 0 %. Ein Widerspruch wird mit **HTTP 400** abgelehnt, ebenso eine
fehlende Kategorie oder ein fehlender Satz. Der Nachlass mindert die
Bemessungsgrundlage seiner Kategorie in der Steueraufschlüsselung (BG-23) und
in den Summen; das Factora-PDF zeigt ihn als eigene Zeile unter der Summe der
Positionen.

**Der Betrag ist Pflicht und zählt.** Factora rechnet ihn nicht aus Basis und
Prozentsatz aus — welche Rundung Ihr System verwendet hat, weiß nur Ihr System.
Abgelehnt wird mit **HTTP 400** (`code = business`, Feld
`header_charges.<n>.<feld>`):

| Fall | `bt` | `rule` |
|---|---|---|
| `amount` fehlt — auch wenn `percentage` und `base_amount` da sind | `BT-92` (Zuschlag: `BT-99`) | `BR-31` (Zuschlag: `BR-36`) |
| `percentage` ohne `base_amount` | `BT-93` (Zuschlag: `BT-100`) | `PEPPOL-EN16931-R041` |
| `amount` weicht um mehr als 0,02 von `base_amount × percentage / 100` ab | `BT-92` (Zuschlag: `BT-99`) | `PEPPOL-EN16931-R040` |

Grund: der Betrag gehört zum Entgelt, einer Pflichtangabe nach § 14 Abs. 4
Nr. 7 UStG; das BMF-Schreiben vom 15.10.2026 (Rn. 8) ordnet die Pflichtangaben
den Geschäftsbegriffen der EN 16931 zu, und dort ist der Betrag Pflicht
(BR-31 / BR-36). Bis Version 0.11.85 galt ein fehlender Betrag als 0,00.

```json
"header_charges": [
  {
    "is_charge": false,
    "amount": "610.94",
    "base_amount": "12218.72",
    "percentage": "5.00",
    "reason_code": "95",
    "reason_text": "Rabatt",
    "vat_category_code": "S",
    "vat_rate": "19.00"
  }
]
```

Mit zwei Positionen zu 12.218,72 € und 3.093,57 € (19 %) sind die
`validation_totals` dazu `14701.35` / `2793.26` / `17494.61`.

## Anhänge — `attachments[]`

Bis zu **10 eingebettete Anhänge**, **max. 15 MB** je Datei und gesamt. Pro
Anhang ist **entweder** `content_base64` **oder** `external_url` anzugeben.
Der MIME-Typ wird gegen eine Whitelist geprüft und der Dateiinhalt
zusätzlich anhand der „Magic Bytes" verifiziert.

**Erlaubte MIME-Typen (BR-CL-24):** PDF, PNG, JPEG, CSV, ODS (OpenDocument), XLSX. `.xls` wird abgelehnt, weil KoSIT es fatal zurückweist.

<!-- felder: attachments[] -->
| Feld | Typ | Pflicht | Default | BT | Bemerkung |
|---|---|---|---|---|---|
| `filename` | string(255) | ja | — | — | Dateiname |
| `mime_type` | string(100) | ja | — | BT-125-1 | `application/pdf`, `image/png`, `image/jpeg`, `text/csv`, ODS, XLSX (BR-CL-24); `.xls` wird abgelehnt |
| `type` | string | nein | `"OTHER"` | — | `INVOICE_IMAGE` / `DELIVERY_NOTE` / `OTHER` |
| `content_base64` | string | bedingt | `""` | BT-125 | eingebettete Datei (XOR `external_url`) |
| `external_url` | string(500) | bedingt | `""` | BT-124 | externer Link (XOR `content_base64`). **Kein Ersatz für eine eingebettete Anlage:** Unterlagen, die zur Rechnung gehören (Leistungsverzeichnis, Stundennachweis, Teilentgelt-Aufstellung), als `content_base64` senden (BMF 15.10.2026 Rn. 4, 14, 19) |
| `document_reference` | string(200) | nein | `""` | BT-122 | Dokumentkennung |
| `description` | string(255) | nein | `""` | BT-123 | Beschreibung |
| `delivery_note_number` | string | nein | `""` | — | bei `type=DELIVERY_NOTE` |

## Zusatzfelder — `extended_fields`

Frei verwendbares Objekt für weitere EN-16931-Felder. Werte aus dem Aufruf
überschreiben etwaige am API-Schlüssel hinterlegte Voreinstellungen.

## Antwort

**Erfolg (Live):** HTTP `201`. **Sandbox:** HTTP `200` mit
`meta.sandbox = true`, `data.id = null`, `data.status = "sandbox"`;
`data.pdf_base64` ist dann eine sichtbar entwertete Vorschau (Wasserzeichen)
bzw. `null` ohne Factora-PDF, `data.xml_base64` ist immer `null` — siehe
[Sandbox & Testing](sandbox.md).

### Prüfnachweis — `data.validation`

Jede Antwort enthält in `data.validation` das KoSIT-Ergebnis der Rechnung
(`severity_max`, `severity_label`, Zähler) und in `data.validation.provenance`,
womit geprüft wurde:

| Feld | Inhalt |
|---|---|
| `customization` | `xrechnung` oder `peppol` — welcher Validator lief |
| `image`, `digest` | Validator-Image und sein `sha256`-Digest |
| `engine` | Version der KoSIT-Engine laut Prüfbericht |
| `scenario` | KoSIT-Szenario, das die Rechnung geprüft hat |
| `rulesets` | Regelsatz-Versionen, gegen die geprüft wurde |
| `validated_at` | Zeitpunkt der gespeicherten Prüfung; in der Sandbox `null` |

Der Nachweis entsteht bei der Finalisierung und wird danach nicht mehr
verändert. Dasselbe Objekt liefert `GET /invoices/{id}/` im Feld
`validation`. Bei Rechnungen, die vor Oktober 2026 geprüft wurden, sind die
`provenance`-Felder `null`: der Validator wurde damals nicht mitgeschrieben
und wird nicht nachgetragen.

### Kommende Regelsatz-Version — `meta.upcoming`

Steht eine neue XRechnung- oder Peppol-Version mit festem Gültig-ab-Datum
bevor, prüft Factora jede Rechnung zusätzlich gegen diese Version und meldet
das Ergebnis in `meta.upcoming` — **beratend**: der Block ändert weder das
Urteil noch den Status noch die Abrechnung der Rechnung, und er wird nicht
gespeichert.

```json
"meta": {"upcoming": {
  "standard": "xrechnung", "version": "4.0.0", "valid_from": "2027-08-01",
  "source": "https://xeinkauf.de/xrechnung/versionen-und-bundles/",
  "status": "rejected",
  "findings": [{"rule": "BR-DE-99", "message": "…",
                "text": "Verstößt gegen XRechnung 4.0.0, gültig ab 2027-08-01 (…): BR-DE-99 …"}]
}}
```

`status` ist `accepted`, `rejected` oder `unavailable` (Prüfung gegen die
kommende Version nicht erreichbar — ohne Folgen für die Rechnung). Factora
schaltet den Block nur für **veröffentlichte, ausführbare** Regelsätze mit
offiziellem Gültig-ab-Datum ein; Entwürfe und Vorversionen nie. Solange keine
solche Version ansteht, fehlt `meta.upcoming`.

### Factora-PDF oder eigene Ansicht

Welche Dateien Sie bekommen, stellen Sie in der Console unter
**Einstellungen → Branding → „Factora erstellt die Rechnung visuell“** ein:

| Einstellung | `data.pdf_base64` | `data.invoice` | `data.xml_base64` |
|---|---|---|---|
| **aus** (Standard für neue Konten) | `null` | geprüfte Rechnungsfelder (wie `GET /invoices/{id}/`) | E-Rechnung |
| **an** | ZUGFeRD-PDF mit Ihrem Branding | fehlt — Antwort wie bisher | E-Rechnung |

Ist die Einstellung aus, prüft, entscheidet (Steuer), validiert (KoSIT),
speichert und berechnet Factora die Rechnung genauso — nur ein Factora-PDF
entsteht nicht. Die Ansicht für den Käufer erzeugen Sie in Ihrer eigenen
Vorlage aus `data.invoice`.

**Rechtlich maßgeblich ist das XML.** Eine E-Rechnung ist das strukturierte
Format nach EN 16931; ein PDF allein ist keine E-Rechnung. Übermitteln Sie
Ihre eigene PDF-Ansicht zusammen mit dem XML, ist sie ein zusätzliches
Dokument — weicht sie vom XML ab, gilt das XML. Alle Pflichtangaben müssen im
XML stehen. Aufzubewahren ist mindestens das XML, unverändert — durch Sie;
Factora archiviert nicht. Quellen:
[BMF — FAQ E-Rechnung](https://www.bundesfinanzministerium.de/Content/DE/FAQ/e-rechnung.html)
(Nr. 12a, 13),
[BStBK — FAQ E-Rechnung](https://www.bstbk.de/downloads/bstbk/steuerrecht-und-rechnungslegung/fachinfos/BStBK_FAQ_E-Rechnung_final.pdf)
(1.3).

Maßgeblich ist die Einstellung **zum Zeitpunkt der Finalisierung**. Eine
spätere Änderung wirkt nur auf neue Rechnungen: `GET /invoices/{id}/pdf/`
einer ohne PDF finalisierten Rechnung antwortet mit `404` und Code
`pdf_not_produced`; der Versand per E-Mail (`/send/`, `/dispatch/`) hängt dann
nur das XML an.

```json
{
  "valid": true,
  "data": {
    "id": 12345,
    "invoice_number": "RE-2026-001",
    "status": "final",
    "total": "1190.00",
    "pdf_base64": "JVBERi0xLjQK…",
    "xml_base64": "PD94bWwgdmVy…"
  },
  "errors": [],
  "meta": {}
}
```

| Feld | Typ | Bemerkung |
|---|---|---|
| `data.id` | integer | interne Rechnungs-ID |
| `data.invoice_number` | string | übernommene Rechnungsnummer (BT-1) |
| `data.status` | string | `final` (Live) bzw. Sandbox-Status |
| `data.total` | string | Bruttobetrag |
| `data.pdf_base64` | string \| null | ZUGFeRD-PDF/A-3 (Base64), nur mit „Factora erstellt die Rechnung visuell“, sonst `null`; Sandbox: entwertete Vorschau mit Wasserzeichen |
| `data.invoice` | object | nur ohne Factora-PDF: geprüfte Rechnungsfelder inkl. Positionen (wie `GET /invoices/{id}/`) |
| `data.xml_base64` | string \| null | XRechnung-XML (Base64) — die E-Rechnung; Sandbox: immer `null` |

Fehlerfälle und Fehlercodes: siehe [API-Überblick](api-overview.md#fehler--und-antwortstruktur).

## Rechnungsnummer schon vergeben — HTTP `409`

Trägt eine Rechnungsnummer bereits eine gebuchte Rechnung, antwortet der
Endpunkt mit `409`. **Das ist kein Grund, den Aufruf zu wiederholen** — die
Antwort enthält die bereits gebuchte Rechnung, damit Sie „ist schon da" von
„nochmal senden" unterscheiden können:

```json
{
  "valid": false,
  "data": {
    "id": 12345,
    "invoice_number": "RE-2026-001",
    "status": "final",
    "profile": "xrechnung",
    "invoice_date": "2026-09-01",
    "created_at": "2026-09-01T08:30:11Z"
  },
  "errors": [
    { "code": "conflict", "field": "", "severity": "error",
      "message": "Rechnungsnummer 'RE-2026-001' existiert bereits." }
  ],
  "meta": {}
}
```

**Was Sie damit tun:** Übernehmen Sie `data.id` als Referenz und behandeln
Sie den Vorgang als abgeschlossen. Die Rechnung existiert, ist finalisiert
und wurde bereits abgerechnet — ein erneutes Senden erzeugt keine zweite
Rechnung und liefert dauerhaft denselben `409`.

Ein `409` **ohne** `data` (also `data: null`) bedeutet etwas anderes: dort
trägt `errors[].code` den Wert `idempotency_in_flight`, ein paralleler
Aufruf mit demselben `Idempotency-Key` läuft gerade. Warten Sie kurz und
fragen Sie das Ergebnis erneut ab.

### Wiederholungen von vornherein vermeiden

Schicken Sie pro Rechnung **einen stabilen** `Idempotency-Key` — dieselbe
UUID bei jedem Wiederholungsversuch derselben Rechnung, nicht bei jedem
Versuch eine neue. Dann liefert der zweite Aufruf die zwischengespeicherte
`201`-Antwort samt PDF und XML zurück (Header `Idempotent-Replayed: true`)
statt eines `409`. Details unter
[Idempotenz](api-overview.md#idempotenz).

Ein Client, der bei jedem Versuch einen neuen Schlüssel erzeugt, umgeht den
Mechanismus: für Factora ist das ein neuer Aufruf, und der scheitert dann an
der Nummer statt am Schlüssel.

## Wichtige Kombinationsregeln

1. Genau eines von `seller_snapshot` / `mandant_id`.
2. Bei befreiten Kategorien (E, AE, K, G, O) Befreiungstext/-code angeben
   (AE/K/G werden automatisch gefüllt).
3. AE/K erfordern eine Käufer-USt-IdNr.; AE nur für B2B/B2G.
4. `validation_totals` müssen zur Positionsberechnung passen — einschließlich
   der Nachlässe und Zuschläge aus `header_charges`.
5. GLN/GTIN, falls angegeben, müssen gültige GS1-Prüfziffern haben.
6. Anhänge: `content_base64` XOR `external_url`.
7. `prepaid_amount` (BT-113) muss ≤ Bruttobetrag sein, sonst 400.

## Bereits beglichene Belege

Läuft die Zahlung außerhalb des Belegs (z. B. Plattform-Abrechnung,
Gutschriftverfahren nach §14 Abs. 2 UStG), ist bei Erstellung nichts mehr
fällig. Empfohlene Kombination:

- `invoice_header.prepaid_amount` = Bruttobetrag → XML trägt BT-113 und
  BT-115 = `0.00` (kein offener Posten beim Empfänger-Import); das PDF
  zeigt „Bereits gezahlt" in der Summenübersicht und ersetzt Bankblock,
  Zahlungs-QR und Fälligkeitszeile durch einen Beglichen-Hinweis.
- `payment_means_code` **nicht** `58`/`59` setzen — z. B. `1` (Instrument
  not defined), `68` (Online payment service) oder `97` (Clearing between
  partners). BR-DE-23-a erzwingt nur bei `58` eine IBAN (BG-17).
- `iban`/`bic` im `seller_snapshot` weglassen, wenn kein Konto auf dem
  Beleg erscheinen soll (Achtung: Tenant-Stammdaten füllen Snapshot-Lücken —
  BG-17 entfällt nur, wenn beide keine IBAN tragen).
- Optional `payment_terms` mit eigenem Hinweistext (BT-20), sonst rendert
  das PDF den Standard-Beglichen-Hinweis.
