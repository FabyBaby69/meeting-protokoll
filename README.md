# Meeting-Protokoll Generator

Meeting-Notizen einfügen → eine Open-Source-KI (läuft direkt im Browser) verfasst ein
formelles Protokoll → rechts erscheint die PDF-Vorschau mit Download-Button.

- **Kostenlos, keine Anmeldung, keine API-Keys** — die KI (Llama 3.2 3B) läuft per WebGPU
  komplett im Browser des Besuchers. Notizen verlassen das Gerät nicht.
- Beim ersten Protokoll wird das KI-Modell einmalig heruntergeladen (~1,7 GB) und danach
  im Browser-Cache gespeichert.
- Voraussetzung: aktuelles Chrome oder Edge am PC (WebGPU).

## Bedienung

1. Notizen ins linke Feld einfügen (Strg+V) — das Protokoll wird automatisch erstellt.
2. Rechts erscheint die PDF-Vorschau; „⬇ PDF herunterladen" speichert die Datei.
