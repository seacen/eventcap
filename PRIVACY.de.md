# Datenschutzerklärung für EventCap

Diese Datenschutzerklärung ist eine Übersetzung der chinesischen Fassung. Bei Abweichungen zwischen den Sprachfassungen ist die chinesische Fassung maßgeblich.

Zuletzt aktualisiert: 16. Dezember 2026

Gültig ab: 16. Dezember 2026

**Zusammenfassung:** EventCap sendet uns keinerlei Daten. Wir betreiben dafür keinen Server; es gibt kein Benutzerkonto, keine Nutzungsanalyse und keine Absturzberichte. EventCap erfasst Ton erst, nachdem Sie es gestartet haben. Das Audio der Vortragenden und Ihr Glossar gehen direkt vom Computer am Veranstaltungsort an Ihr eigenes Konto bei Alibaba Cloud Model Studio; alle übrigen Daten bleiben auf dem Computer. Unsere Website zählt Besuche, ohne Cookies (siehe Ziffer 6).

## 1. Wer wir sind

EventCap wird von Seacen Zhao, einem Einzelentwickler („wir“, „uns“), bereitgestellt. Diese Datenschutzerklärung gilt für die EventCap-App, das Befehlszeilentool `eventcap` und den zugehörigen Agent-Skill (zusammen „EventCap“) unter Mac und Windows sowie für die Website eventcap.seacen.dev.

## 2. Auf Ihrem Computer gespeicherte Daten

EventCap speichert in seinem Datenordner (`~/Library/Application Support/EventCap/data/` auf dem Mac, `%APPDATA%\EventCap\data\` unter Windows): eine Aufnahme jeder Session (die Aufnahme können Sie vor dem Start ausschalten); Untertitelprotokolle (Originaltext, Übersetzungen, Zeitangaben, Verbindungsstatus und Nutzung); Glossare, die Personennamen sowie die Namen von Kolleginnen und Kollegen enthalten können, die Übersetzungen bestätigt haben; Branding-Dateien, Logos und Schriften; Einstellungen; und Ihre Workspace-Adresse.

Ihr API-Schlüssel wird vom Betriebssystem verschlüsselt (Schlüsselbund auf dem Mac, DPAPI unter Windows), und weder die Befehlszeile noch Agenten können ihn lesen. Aufnahmen und Protokolle werden nicht gesondert verschlüsselt; schützen Sie den Computer daher mit einem Passwort.

## 3. An Model Studio übermittelte Daten

Während Untertitel laufen, sendet EventCap das Audio und das Glossar über verschlüsselte Verbindungen direkt vom Computer am Veranstaltungsort an den Model-Studio-Workspace, den Sie mit Ihrem API-Schlüssel eingetragen haben, und empfängt den Originaltext und die Übersetzungen. EventCap akzeptiert nur Adressen von Model Studio. Außerdem verbindet es sich einmal, wenn Sie einen API-Schlüssel speichern, um ihn zu prüfen, und sendet die Aufnahme einer Session erneut, wenn Sie diese Session erneut übersetzen. Mit keinem anderen Ziel stellt EventCap eine Verbindung her.

Model Studio verarbeitet diese Daten auf Grundlage Ihres Vertrags mit Alibaba Cloud und der Datenschutzrichtlinie von Alibaba Cloud; die Nutzung wird Ihrem Model-Studio-Konto berechnet. Wir erhalten diese Daten nicht und haben keinen Zugriff darauf. Der Übersetzungsdienst läuft in der Region Ihres Workspace (zum Beispiel in der Region Peking in Festlandchina); befindet sich der Computer am Veranstaltungsort in einem anderen Land oder einer anderen Region, werden Audio und Glossar grenzüberschreitend übermittelt.

## 4. Vortragende und Publikum

**Informieren Sie die Vortragenden vor der Veranstaltung darüber, dass ihr Vortrag aufgenommen, in der Cloud übersetzt und auf Bildschirmen am Veranstaltungsort angezeigt wird, und holen Sie alle an Ihrem Ort erforderlichen Einwilligungen ein** (siehe Ziffer 5 der [Nutzungsbedingungen](./TERMS.de.md)).

EventCap nutzt nur Ton von einem Mikrofon oder Audiointerface, nie die Kamera. Um den Ton zu erfassen, den ein Mac abspielt, fragt macOS die Berechtigung „Aufnahme von Bildschirm & Systemaudio“ ab; EventCap nutzt sie nur für Ton und zeichnet Ihren Bildschirm nicht auf.

## 5. Weitere Dritte

- **Microsoft Store:** Die Windows-Version wird über den Microsoft Store installiert, aktualisiert und lizenziert, nach Maßgabe der Datenschutzerklärung von Microsoft.
- **GitHub:** Wenn Sie EventCap von GitHub oder unserer Website herunterladen, kann GitHub Ihre IP-Adresse nach Maßgabe seiner Datenschutzerklärung protokollieren.
- **Agenten:** EventCap legt seinen Skill in den Skill-Ordnern der auf dem Computer installierten Agenten ab (etwa Claude Code oder Codex). Wenn Sie EventCap über einen Agenten nutzen, kann der Agent Ihre Glossare, Branding-Dateien und Session-Protokolle lesen und ändern und sie an den von ihm genutzten Modelldienst senden, nach Maßgabe der Bedingungen seines Anbieters.

## 6. Daten, die wir erhalten

Wir erhalten Daten nur, wenn:

- **Sie uns eine E-Mail schreiben:** Wir erhalten Ihre E-Mail-Adresse und Ihre Nachricht und verwenden sie nur, um zu antworten.
- **Sie unsere Website besuchen:** Um zu sehen, wie die Website genutzt wird, zählen wir Besuche auf unserem eigenen Server. Wir erfassen die Seiten, die Sie aufrufen, die Website, über die Sie zu uns gekommen sind, die Download-Schaltflächen, die Sie anklicken, sowie Ihren Browser, Ihr Gerät, Ihre Sprache und Ihren ungefähren Standort. Die Besuchsstatistik verwendet keine Cookies und speichert Ihre IP-Adresse nicht, und Browser, die Do Not Track senden, werden nicht gezählt. Die Website setzt nur dann ein Cookie, wenn Sie die Sprache wechseln, um Ihre Wahl zu speichern; es wird nicht für die Statistik verwendet.

Gilt für Sie das Datenschutzrecht der EU oder des Vereinigten Königreichs (DSGVO), sind unsere Rechtsgrundlagen: Die Beantwortung Ihrer E-Mail ist zur Bearbeitung Ihrer Anfrage erforderlich und liegt in unserem berechtigten Interesse, Nutzern zu antworten; die kurzzeitige Verwendung Ihrer IP-Adresse, während die Website eine Seite ausliefert, und das Speichern des Sprach-Cookies liegen in unserem berechtigten Interesse, die Website zu betreiben und die von Ihnen gewählte Sprache zu speichern; das Zählen von Besuchen liegt in unserem berechtigten Interesse, zu verstehen, wie die Website genutzt wird.

Wir verkaufen und vermieten Ihre Daten nicht und geben sie an niemanden weiter.

## 7. Aufbewahrung und Löschung

Aufnahmen, Untertitelprotokolle (die echte Namen enthalten können) und Glossare bleiben auf Ihrem Computer, bis Sie sie löschen; EventCap löscht nie etwas von selbst. Wenn Sie in EventCap eine Session löschen, werden ihre Aufnahme und ihre Untertitelprotokolle zusammen gelöscht und lassen sich nicht wiederherstellen. Das Entfernen der EventCap-App löscht weder den Datenordner noch den gespeicherten API-Schlüssel; wie Sie alles entfernen, steht unter [EventCap und seine Daten entfernen](https://eventcap.seacen.dev/docs/uninstall/). Für Daten, die bereits an Model Studio übermittelt wurden, gelten die Richtlinien von Alibaba Cloud. Die Besuchsstatistik der Website wird 25 Monate lang auf unserem Server aufbewahrt.

## 8. Ihre Rechte

Ihre Daten in EventCap liegen auf Ihrem Computer, und Sie können sie jederzeit einsehen, kopieren, ändern und löschen. Für E-Mails, die Sie uns senden, können Sie Auskunft, Berichtigung oder Löschung verlangen; wir antworten innerhalb von 15 Arbeitstagen. Gilt für Sie das Datenschutzrecht der EU oder des Vereinigten Königreichs, haben Sie außerdem das Recht, die Einschränkung der Verarbeitung Ihrer Daten zu verlangen oder ihr zu widersprechen, Ihre Daten in einem gängigen Format zu erhalten und sich bei der Datenschutzaufsichtsbehörde an Ihrem Wohnort zu beschweren.

## 9. Kinder

EventCap richtet sich an Organisationen, die Veranstaltungen durchführen, und ist nicht für Kinder unter 14 Jahren bestimmt.

## 10. Änderungen dieser Datenschutzerklärung

Wir veröffentlichen aktualisierte Fassungen mit ihrem Datum auf unserer Website und veröffentlichen wesentliche Änderungen mindestens sieben Tage vor ihrem Inkrafttreten. Bevor EventCap Daten an ein neues Ziel sendet, weisen wir in dieser Datenschutzerklärung darauf hin. Ihre Rechte nach dieser Datenschutzerklärung schränken wir nicht ohne Ihre ausdrückliche Einwilligung ein.

## 11. Kontakt

- E-Mail: mail@seacen.dev
- Website: [eventcap.seacen.dev](https://eventcap.seacen.dev)
