# Sternenstaub Sammler

Ein Idle-Clicker für den Browser. Klicks auf den Planeten sammeln Sternenstaub. Damit lassen sich Verbesserungen kaufen, die den Ertrag pro Klick erhöhen oder automatisch Sternenstaub erzeugen. Meilensteine schalten Erfolge frei.

## Lokal spielen

```bash
git clone https://github.com/Voyeger12/Stardust-collector.git
cd Stardust-collector
python -m http.server 8000 --bind 127.0.0.1
```

Im Browser [http://127.0.0.1:8000](http://127.0.0.1:8000) öffnen. Python wird nur für den lokalen Server benötigt. Das Spiel besteht aus einer HTML-Datei und benötigt keinen Build-Schritt.

## Aufbau und Spielstand

In [`index.html`](index.html) liegen Oberfläche, CSS und JavaScript. Der Spielzustand verwaltet Sternenstaub, Upgrades und freigeschaltete Erfolge. Ein Zeitintervall verbucht passive Einnahmen. Der Browser speichert den Fortschritt per `localStorage` unter dem Schlüssel `stardustClicker`.

## Prüfung

Der Stand enthält keine automatisierten Tests. Zum manuellen Prüfen den Planeten anklicken, ein passives Upgrade kaufen, den steigenden Sternenstaub beobachten und nach dem Neuladen den gespeicherten Fortschritt prüfen.
