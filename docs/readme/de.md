![Titelbanner von n8n](https://raw.githubusercontent.com/n8n-io/n8n/master/assets/readme-banner.jpg)

<div align="center" dir="ltr">

[English](../../README.md) · [فارسی](fa.md) · **Deutsch** · [العربية](ar.md) · [Español](es.md) · [Français](fr.md) · [日本語](ja.md) · [Português (Brasil)](pt-BR.md) · [Русский](ru.md) · [Türkçe](tr.md) · [简体中文](zh-CN.md)

</div>

# n8n – Die Plattform für KI-Agenten und Workflow-Automatisierung

Mit der Fair-Code-Plattform n8n entwickelst du KI-Agenten und Workflows und stellst sie bereit. Kombiniere den visuellen Editor mit eigenem Code, betreibe n8n selbst oder in der [Cloud](https://app.n8n.cloud/login) und nutze über 1.500 Integrationen. Vom Prototyp bis zum produktiven Einsatz kannst du dich bei der täglichen Arbeit auf die KI-Automatisierung verlassen.

![Screenshot der Benutzeroberfläche von n8n.io](https://raw.githubusercontent.com/n8n-io/n8n/master/assets/n8n-screenshot-readme.png)

## Die wichtigsten Funktionen

- **Automatisierung mit integrierter KI** – Entwickle KI-Workflows und mehrstufige Agenten mit deinen eigenen Daten, Modellen und Werkzeugen und nimm sie in Betrieb
- **Freie Modellwahl ohne Anbieterbindung** – Nutze Modelle von OpenAI, Anthropic oder Google sowie Open-Source-Modelle und wechsle den Anbieter, ohne deine Architektur zu ändern
- **Vom Prototyp bis zum produktiven Einsatz** – Entwirf mehrstufige KI-Workflows mit Entscheidungslogik, Werkzeugaufrufen und manuellen Freigaben und behalte jeden Ausführungsschritt im Blick
- **Eigener Code nach Bedarf** – Ergänze den visuellen Editor mit JavaScript, Python und npm-Paketen für anspruchsvolle KI-Workflows
- **KI für Unternehmen** – Betreibe n8n auf deiner eigenen Infrastruktur oder stelle es sicher bereit. Rollenbasierte Zugriffsrechte, Audit-Protokolle und Funktionen für den Umgang mit sensiblen Daten unterstützen dich dabei
- **Vorhandene Systeme einbinden** – Nutze über 1.500 Integrationen und mehr als 9.000 [Workflow-Vorlagen](https://n8n.io/workflows), um KI mit deinen bestehenden Systemen zu verbinden

## Schnellstart

Mit unserem Installationsskript kannst du n8n sofort ausprobieren. Dafür brauchst du [Docker](https://www.docker.com/).

```sh
curl -fsSL https://get.n8n.io | sh
```

Du kannst n8n auch manuell mit [Docker](https://docs.n8n.io/hosting/installation/docker/) bereitstellen.

```
docker volume create n8n_data
docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

Öffne den Editor unter http://localhost:5678

## Ressourcen

- 📚 [Dokumentation](https://docs.n8n.io)
- 🔧 [Über 1.500 Integrationen](https://n8n.io/integrations)
- 💡 [Beispiel-Workflows](https://n8n.io/workflows)
- 🤖 [Leitfaden zu KI und LangChain](https://docs.n8n.io/advanced-ai/)
- 👥 [Community-Forum](https://community.n8n.io)
- 📖 [Anleitungen aus der Community](https://community.n8n.io/c/tutorials/28)

## Hilfe

Brauchst du Hilfe? In unserem Community-Forum erhältst du Unterstützung und kannst dich mit anderen austauschen.
[community.n8n.io](https://community.n8n.io)

## Lizenz

n8n folgt dem [Fair-Code-Modell](https://faircode.io) und wird unter der [Sustainable Use License](https://github.com/n8n-io/n8n/blob/master/LICENSE.md) und der [n8n Enterprise License](https://github.com/n8n-io/n8n/blob/master/LICENSE_EE.md) vertrieben.

- **Einsehbarer Quellcode** – Du kannst den Quellcode jederzeit einsehen
- **Selbst hosten** – Du kannst n8n überall bereitstellen
- **Erweiterbar** – Du kannst eigene Nodes und Funktionen hinzufügen

Für zusätzliche Funktionen und Support sind [Enterprise-Lizenzen](mailto:license@n8n.io) erhältlich.

Weitere Informationen zum Lizenzmodell findest du in der [Dokumentation](https://docs.n8n.io/n8n-community-license/).

## Mitwirken

Hast du einen Fehler 🐛 entdeckt oder eine Idee für eine neue Funktion ✨? Unser [Leitfaden für Mitwirkende](https://github.com/n8n-io/n8n/blob/master/CONTRIBUTING.md) erklärt, wie du deine Entwicklungsumgebung einrichtest und welche Vorgehensweisen sich bewährt haben.

### Einen Pull Request an diesen Fork senden

1. [Erstelle einen Fork dieses Repositorys](https://github.com/mohamadkheiry/n8n/fork) oder nutze deinen vorhandenen Fork.
2. Erstelle einen neuen Branch auf Basis von `master` im Repository `mohamadkheiry/n8n`. Nimm deine Änderungen vor, teste sie und pushe den Branch in deinen Fork.
3. [Öffne die Vergleichsseite](https://github.com/mohamadkheiry/n8n/compare/master...master?expand=1) und wähle bei Bedarf **compare across forks**. Wähle unter **base repository** `mohamadkheiry/n8n`, unter **base** `master`, unter **head repository** deinen Fork und unter **compare** deinen Branch.
4. Klicke auf **Create pull request**. Beschreibe deine Änderung und wie du sie getestet hast. Sende dann den Pull Request ab.

[Pull Requests für diesen Fork ansehen](https://github.com/mohamadkheiry/n8n/pulls)

## Komm ins Team

Möchtest du die Zukunft der Automatisierung mitgestalten? Schau dir unsere [Stellenangebote](https://n8n.io/careers) an und werde Teil unseres Teams!

## Was bedeutet n8n?

**Kurz gesagt** steht n8n für „nodemation“ und wird „n-eight-n“ ausgesprochen.

**Die ausführliche Antwort** von Jan Oberhauser in deutscher Übersetzung

„Diese Frage wird mir ziemlich oft gestellt (öfter, als ich erwartet hatte). Deshalb dachte ich, ich beantworte sie am besten hier. Als ich nach einem guten Namen für das Projekt suchte, für den auch noch die Domain frei war, merkte ich sehr schnell, dass alle guten Namen, die mir einfielen, schon vergeben waren. Am Ende entschied ich mich also für ‚nodemation‘. Der erste Teil, ‚node-‘, kommt daher, dass das Projekt eine Ansicht mit Knoten und auch Node.js verwendet. Der zweite Teil, ‚-mation‘, stammt von ‚automation‘, denn bei der Automatisierung soll das Projekt ja helfen. Allerdings war mir der Name zu lang. Ich konnte mir nicht vorstellen, jedes Mal so ein langes Wort in die Kommandozeile einzugeben. So kam ich schließlich auf ‚n8n‘.“ – **Jan Oberhauser, Gründer und CEO von n8n.io**
