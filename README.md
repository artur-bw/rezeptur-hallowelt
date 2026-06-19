# Rezeptur – HalloWelt

Eine minimale statische Webseite: Überschrift **„Rezeptur"** und der Text
**„HalloWelt"**. Gedacht als einfaches Beispiel für eine benutzerdefinierte
Webseite auf dem Webserver einer SIMATIC S7-1500 / S7-1200 G2 (S7 Web API),
funktioniert aber genauso in jedem Browser.

## Inhalt

- [`index.html`](index.html) – die komplette Seite (HTML + etwas CSS, keine Abhängigkeiten)

## Ansehen

`index.html` einfach im Browser öffnen – oder lokal ausliefern:

```bash
python -m http.server 8000
# dann http://localhost:8000 öffnen
```

## Einsatz auf einer SIMATIC-CPU

Den Ordner als benutzerdefinierte Web-App auf den CPU-Webserver laden
(z. B. über den Siemens *Web Application Manager* oder die S7 Web API).
Aufruf danach unter `https://<cpu-adresse>/~<app-name>`.

## Lizenz

MIT
