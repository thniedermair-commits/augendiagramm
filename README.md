# Augendiagramm – wie das Auge entsteht

Interaktive Animation für den Unterricht (Elektroniker/-innen für Geräte und Systeme, 12. Klasse): Aus einem zufälligen Bitstrom werden Ausschnitte von je 2 Bitdauern herausgeschnitten und übereinandergelegt, bis das Augendiagramm sichtbar wird.

**Im Browser öffnen:** https://thniedermair-commits.github.io/augendiagramm/

Alternativ `augendiagramm.html` herunterladen und im Browser öffnen (funktioniert offline, ohne Installation).

## Lehrschritte

| Schritt | Inhalt |
|---|---|
| 1 Bitstrom | Ausschneiden und Überlagern in Zeitlupe |
| 2 Bandbreite | Tiefpass und Intersymbolinterferenz (ISI) |
| 3 Rauschen | Auge schließt sich vertikal, Augenhöhe |
| 4 Jitter | Auge schließt sich horizontal, Augenbreite |
| 5 Realer Kanal | Häufigkeitsdarstellung, Q-Faktor, Bitfehler |
| Frei | Alle Regler frei einstellbar |

## Tasten

Leertaste: Start/Pause · →: Einzelschritt · C: Löschen · 1–6: Lehrschritte · F: Vollbild

## Modell

NRZ-Signal mit ±1 V, Kanal aus zwei gleichen RC-Tiefpässen in Reihe. f_g ist die Grenzfrequenz eines einzelnen RC-Glieds. Rauschen und Jitter sind normalverteilt.

## Dateien

- `augendiagramm.html` – die komplette Animation
- `index.html` – Weiterleitung für den kurzen Link
