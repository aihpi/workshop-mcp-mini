# MCP-Server-Prüfraster

> Prüfen Sie damit **jeden Server**. Die meisten Antworten finden Sie auf der Seite im Server-Verzeichnis oder auf der Website des Anbieters. 


**Server:** `____________________`  **Anbieter:** `____________________`

**Hilfsmittel für die Prüfung:** offizielle Registry · MCP Inspector (zeigt, welche Tools ein Server tatsächlich bereitstellt) · mcp-scan (prüft die Tool-Beschreibungen). *Ein Eintrag in einer Registry ist keine Sicherheitszertifizierung.*

## 1. Wer steckt dahinter?

- ☐ **Erstanbieter** (der Hersteller des Tools selbst, z. B. der CRM-Anbieter) ☐ **Verifizierter Anbieter / Eintrag in der offiziellen Registry** ☐ **Community / unbekannte Herkunft**
- ☐ Ist der Quellcode öffentlich? ☐ Wird er aktiv gepflegt (aktuelle Updates, viele Nutzer)?
- 🚩 **Warnsignal:** Der Name ahmt einen bekannten Anbieter nach, stammt aber gar nicht von ihm.

## 2. Was darf er in Ihrem Namen tun?

- ☐ **Nur lesen** ☐ **Schreibt oder ändert Daten** ☐ **Unumkehrbare Aktionen** (senden, löschen, bezahlen, veröffentlichen)
- Welche Zugangsdaten braucht er? `____________________` Lassen sich die Rechte eng fassen (Nur-Lese-Token, nur ein Postfach, nur ein Projekt — nicht Ihr Admin-Konto)?

## 3. Wo läuft er, und wohin fließen Ihre Daten?

- ☐ **Lokal** (läuft auf Ihrem Rechner — fremder Code mit Ihren Benutzerrechten) ☐ **Remote** (in der Cloud des Anbieters — Ihre Daten verlassen Ihren Einflussbereich)
- Falls remote: Vertrauen Sie dem Anbieter diese Daten ohnehin schon an? Ist der Zugriff sauber abgesichert (z. B. per OAuth)? *Auch seriöse Anbieter machen hier Fehler.*

## 4. Wird die Kombination gefährlich? (den ganzen Workflow betrachten, nicht nur den einzelnen Server)

Kreuzen Sie an, womit Ihr **Workflow insgesamt** in Berührung kommt:

- ☐ **Private Daten** (Kundendaten, interne Dokumente, E-Mails)
- ☐ **Inhalte von Fremden** (eingehende E-Mails, Webseiten, Tickets, Uploads — alles, was ein Angreifer verfassen könnte)
- ☐ **Ein Weg nach außen** (kann senden, posten oder veröffentlichen)

**Alle drei angekreuzt = die „tödliche Kombination" (Lethal Trifecta).** Eine versteckte Anweisung in fremden Inhalten kann den Agenten dazu bringen, private Daten nach außen zu schicken. **Regel der Zwei:** Erlauben Sie höchstens zwei der drei; die dritte nur mit menschlicher Freigabe.

## 5. Könnten Sie mit dem schlimmsten Fall leben?

Angenommen, der Server wäre morgen bösartig oder gehackt: Welchen maximalen Schaden könnte er mit den Rechten anrichten, die Sie ihm gegeben haben? `____________________`
Was würde den Schaden begrenzen? ☐ menschliche Freigabe für unumkehrbare Aktionen ☐ möglichst wenige Rechte ☐ Protokolle, die Sie im Nachhinein prüfen können

## Urteil

☐ 🟢 **Einsetzen**  ☐ 🟡 **Einsetzen, mit diesen Auflagen:** `____________________`  ☐ 🔴 **In diesem Kontext nicht einsetzen**

**Begründung (eine Zeile):** `____________________________________________`

---

*(Rückseite)*

## Empfehlungen

| ✅ | ❌ |
|---|---|
| Zuerst nach offiziellen Servern suchen | Server anbinden, die Sie nicht geprüft haben oder denen Sie nicht vertrauen |
| Nur die nötigsten Rechte vergeben: Lesezugriff, eng gefasst, kurzlebig, ein eigenes Konto für den Agenten | Dem Agenten Ihr Admin-Konto geben oder Schlüssel und Passwörter in Prompts schreiben |
| Alles Unumkehrbare (senden, löschen, bezahlen) von einem Menschen freigeben lassen | Einen Agenten gleichzeitig fremde Inhalte lesen, private Daten sehen **und** nach außen senden lassen |
| Gezielt auswählen: wenige, gut beschriebene Tools pro Anwendungsfall | Dutzende Tools auf einmal einbinden. Das mindert die Leistung und erhöht die Sicherheitsrisiken. |
| Server-Updates wie Software-Updates behandeln: prüfen, was sich geändert hat | Darauf vertrauen, dass ein Server, der sich gestern korrekt verhielt, das auch morgen tut (Stichwort „Rug Pull") |
| Lokale Server in einem Container betreiben, der Datei-, Netzwerk- und Systemzugriff begrenzt | Einen lokalen Server mit Ihren vollen Benutzerrechten laufen lassen |
| Jeden Tool-Aufruf möglichst protokollieren: wer, wann, welches Tool | Erst nach einem Vorfall feststellen, dass nichts protokolliert wurde |

**Konkret sollen Sie auf folgendes achten:** zu weit gefasste Rechte · offengelegte Zugangsdaten · Prompt Injection · Tool Poisoning · Rug Pull · Angriffe über die Lieferkette (Supply Chain).

**Das Modell wählt seine Tools, indem es deren Beschreibungen liest. Diese Beschreibungen — und alles, was ein Tool zurückliefert — sind Text, der das Modell steuert. Prüfen Sie deshalb, was Sie zulassen.**
