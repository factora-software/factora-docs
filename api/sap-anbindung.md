# SAP-Anbindung

**Vorabversion.** Der SAP-Connector liest Fakturabelege aus SAP (nur lesend), ruft `POST /api/v1/invoices/atomic/` mit Ihrem API-Key auf und legt die E-Rechnung (XML) und, falls Ihr Konto es erzeugt, das PDF als Dateien ab. Er ist gegen die Factora-API und gegen Beispielbelege der SAP-Testumgebung geprüft, **nicht** gegen ein produktives deutsches SAP-System (siehe „Grenzen“). Sie laden den Connector in der Console unter „Integrationen“ (Verweis auf GitHub) herunter.

### Was die Anbindung leistet

- Der Connector liest Belege per OData (`API_BILLING_DOCUMENT_SRV`) oder aus einer JSON-Datei.
- Die Steuerentscheidung trifft Factora, nicht der Connector. Bei **positivem Steuersatz** (19 %, 7 %) sendet er nur den Satz, Factora leitet `S` ab und prüft den Satz. Bei grenzüberschreitenden Warenlieferungen genügen Tatsachen (Warenlieferung, Lieferland, Leistungsdatum, USt-IdNr. des Käufers), Factora leitet `K` oder `G` ab.
- Nur für **Steuerkennzeichen mit 0 %** braucht er eine Zuordnung, die der Steuerberater je Kunde pflegt: Kategorie (`E`, `AE`, `G`, `K`, `O`) mit Befreiungsgrund. Fehlt ein Eintrag, bricht der Connector für diesen Beleg ab und sendet nichts. Aus 0 % wird nie von selbst `Z`.
- Derselbe Beleg zweimal gesendet ergibt dieselbe Rechnung: Der Connector bildet den `Idempotency-Key` stabil aus Mandant und Belegnummer.

### Voraussetzungen

| Zugang | Wofür | Wer |
|---|---|---|
| Factora-Konto mit **Steuerprofil** (regelbesteuert oder Kleinunternehmer) | Das Profil entscheidet, was Factora ableitet | Kunde, Steuerberater |
| API-Key (`fa_test_…` zum Testen, `fa_live_…` produktiv), Scope `invoices:write` | Aufruf der API | Kunde, in der Console unter „API-Keys“ |
| SAP-Benutzer mit Leserechten auf `API_BILLING_DOCUMENT_SRV` | Belege lesen | SAP-Basis |
| Rechner mit Windows oder Linux, erreichbar zu SAP und zu Factora (Python ist nicht nötig) | Der Connector läuft dort | Kunde |

Geben Sie dem Connector einen **eigenen Key**. Der Assistent legt ihn im Windows-Tresor des Benutzers bzw. unter Linux in einer nur für den Benutzer lesbaren Datei ab, nicht in der Konfigurationsdatei. Hat der Key eine IP-Whitelist, muss die Adresse des Connector-Rechners dort stehen.

### Einrichtung

1. **Ausleitweg klären.** Der Connector liest per OData. Setzt der Kunde IDoc oder SAP DRC ein, ist das ein anderer Weg und aktuell nicht abgedeckt.
2. **Herunterladen:** In der Console unter „Integrationen“ zur GitHub-Seite für Ihr Betriebssystem wechseln (je ein Repository für Windows und Linux) und unter „Assets“ die Datei laden (Windows: ZIP, Linux: tar.gz), entpacken und die Prüfsumme (SHA-256) mit `SHA256SUMS` vergleichen.
3. **Starten:** Unter Windows `sap-connector.exe` doppelklicken, unter Linux `./sap-connector`. Das Programm ist nicht signiert: Windows kann beim ersten Start warnen („Weitere Informationen“ → „Trotzdem ausführen“). Der Assistent fragt der Reihe nach den **Live-Key** (verdeckt, wird geprüft), den **Installationspfad**, SAP-Adresse und -Zugang, Firmendaten, Einheiten und Belegarten, den **Startpunkt** (eine Belegnummer; vorher wird nichts gesendet) und den Zeitplan. Das Programm wird in den gewählten Pfad kopiert und von dort gestartet.
4. **Konfiguration ergänzen:** Der Assistent legt `config/tenant.json` an. Der Steuerberater ergänzt dort `customers` (Anschrift der Rechnungsempfänger je Kundennummer, denn der SAP-Beleg enthält keine Adresse) sowie `tax_codes` und `zero_vat_reasons` für die 0-%-Kennzeichen.
5. **Lücken finden:** Der Befehl `sap-connector --check-mapping --file <Beleg.json> --config <tenant.json>` liest Beispielbelege (JSON im OData-Format) und listet fehlende Zuordnungen mit `FEHLT`. Wiederholen, bis er ohne Fehler endet.
6. **Probelauf:** `sap-connector sync --dry-run --home <Installationspfad>` zeigt, welche Belege gesendet würden, ohne etwas zu senden.
7. **Sandbox-Test** mit dem `fa_test_`-Key: Die Sandbox speichert nichts und liefert kein XML, zeigt aber Annahme oder Ablehnung mit Feld und Regel.
8. **Live-Test** mit dem `fa_live_`-Key und wenigen Testbelegen mit klar erkennbarer Nummer. XML und Prüfurteil kontrollieren, denselben Beleg erneut senden: Es entsteht keine zweite Rechnung.
9. **Abnahme durch den Steuerberater:** Stichprobe der erzeugten XML gegen die SAP-Belege (Beträge, Sätze, Kategorien).

### Wenn etwas abgelehnt wird

- **Der Connector bricht vor dem Senden ab:** fehlender Eintrag für ein 0-%-Kennzeichen, fehlende Leitweg-ID, unbekannte Einheit oder Belegart, fehlende Käuferadresse oder Positionen, die den Kopf-Nettowert nicht decken (Kopfkonditionen sind nicht abgebildet). Die Meldung nennt Beleg und Position.
- **`400` von Factora:** Die Meldung nennt Feld und Regel, zum Beispiel fehlende Telefonnummer des Verkäufers (BR-DE-27) oder fehlende elektronische Adresse des Käufers (BT-49).
- **`409`:** Die Rechnungsnummer ist schon gebucht. Der Connector meldet „bereits gebucht“.
- **Erwartet `S`, Factora liefert `E`:** Bei einem Konto im Kleinunternehmer-Profil leitet Factora für positive Sätze `E` ab. Prüfen Sie das Steuerprofil des Kontos.

### Grenzen

- **Belegt:** Aufruf der API mit Bearer-Key und stabilem Idempotency-Key; Ableitung von `S`, `E`, `G` und `K` an einem regelbesteuerten Test-Konto mit Prüfurteil ohne Befund; Lesen und Abbilden von Beispielbelegen der SAP-Testumgebung (US-Daten); Installation und Dauerbetrieb mit den gebauten Paketen unter Windows und in Linux-Containern (RHEL-8-kompatibel, SLES 15 SP6, Debian 13) gegen eine nachgebildete SAP-Schnittstelle und die Factora-Sandbox.
- **Nicht belegt:** ein produktives deutsches SAP-System, der deutsche Steuerfall mit einer MwSt-Konditionsart, die Leitweg-ID aus dem SAP-Kopftext `EDDE`, S/4HANA On-Premise, die Prüfung der USt-IdNr. über VIES und der Gelangensnachweis bei innergemeinschaftlichen Lieferungen, Windows Server 2016, SLES 15 vor SP6, das Anlegen der Windows-Aufgabe in der Aufgabenplanung sowie das Verhalten von SmartScreen und Virenscannern bei unsignierten Programmen.
- **Nicht abgedeckt:** Rückschreiben nach SAP, Gutschriften, Anzahlungen, Kopfkonditionen, EU-Dreiecksgeschäfte (Abbruch), IDoc und SAP DRC als Eingang, Versand und Aufbewahrung der E-Rechnung. Factora archiviert nicht: Bewahren Sie das XML unverändert auf.

Der Connector ersetzt weder die steuerliche Prüfung durch den Steuerberater noch die Festlegung, welche SAP-Belege als E-Rechnung ausgehen.
