# DESaster

Interaktive, deutschsprachige Lernseite zum Feistelnetzwerk des Data Encryption Standard (DES).

[Simulation öffnen](https://ginux42.github.io/DESaster/)

[Unterrichtsskript „DES einfach erklärt“ lesen oder drucken](https://ginux42.github.io/DESaster/des-einfach-erklaert.html)

## Einstieg für den Unterricht

| Modus | Was Teilnehmer ausprobieren können |
| --- | --- |
| **Demo · DES** | Einen 64-Bit-Block durch 16 Runden verfolgen, Zwischenwerte in Binär- oder Hexadezimalschreibweise lesen und den Geheimtext mit demselben Schlüssel wieder entschlüsseln. |
| **Ein Bit kippen** | Zwei Durchläufe mit demselben Schlüssel vergleichen und die veränderten Bits nach jeder Runde zählen. |
| **Rundenausgang vorhersagen** | Die neue linke Hälfte aus dem Schaltbild ableiten und die eigene Antwort prüfen. |
| **Lernmodus · Feistel von Hand** | Im Tutorial einen 8-Bit-Block in zwei Runden von Hand verschlüsseln. Anschließend eine zufällig erzeugte Klausurübung mit Rückmeldung zu jedem Zwischenwert lösen. |

Das Handrechenmodell verwendet eine vereinfachte Rundenfunktion aus XOR und Linksrotation. Die vollständige DES-Demo zeigt zusätzlich Expansion, S-Boxen und Permutationen.

## Lokal starten

Laden Sie `index.html` herunter und öffnen Sie die Datei im Browser. HTML, CSS und JavaScript sind in dieser Datei enthalten. Die Simulation läuft ohne Installation, Build oder Server.

## Beispiel für die DES-Demo

| Klartext (Hex) | Schlüssel (Hex) | Geheimtext (Hex) |
| --- | --- | --- |
| `0123456789ABCDEF` | `133457799BBCDFF1` | `85E813540F0AB405` |

Mit **Ergebnis entschlüsseln** können Sie prüfen, ob wieder der ursprüngliche Klartext entsteht.

## Veröffentlichung

GitHub Pages stellt die `index.html` im Stammverzeichnis des Branches `main` bereit. DES dient hier als historisches Lehrbeispiel. [DES-Spezifikation bei NIST](https://csrc.nist.gov/pubs/fips/46-3/final)
