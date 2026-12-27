---
title: "Privacy Policy (Deutsch) — Local LLM Tycoon"
---

> Dies ist eine Übersetzung zur besseren Verständlichkeit. Weicht sie von der englischen Fassung ab, ist die englische Fassung maßgeblich. [English](../privacy-policy)

# Datenschutzerklärung — Local LLM Tycoon

**Herausgeber:** One More Box („wir“, „uns“)
**Gültig ab:** 27. Dezember 2026
**Kontakt:** onemoreboxplz@gmail.com · 3-105, 12, Gaya-daero 284beon-gil, Sasang-gu, Busan, Republic of Korea

Diese Erklärung beschreibt, was mit Ihren Daten geschieht, wenn Sie „Local LLM Tycoon“ spielen, ein Online-Idle-/Tycoon-Spiel für Android (Google Play) und iPhone (Testversion über Apple TestFlight). Wir halten sie kurz und verständlich.

## 1. Die Kurzfassung
- Sie melden sich mit Google Play Games oder mit Ihrem Google-Konto an. Bei einem Google-Konto sendet Google zusätzlich ein Anmeldetoken mit Ihrer E-Mail-Adresse, Ihrem Namen und dem Link zu Ihrem Profilbild. Es dient nur zur Prüfung der Anmeldung; das Spiel speichert diese Angaben nicht. Unser Spielserver (Unity Gaming Services) weist Ihrem Konto eine Spieler-ID zu.
- Sie können sich auch mit Apple anmelden. Auf dem iPhone ist das der einzige Weg. Wir fragen Apple weder nach Ihrem Namen noch nach Ihrer E-Mail-Adresse. Wir erhalten nur eine Benutzernummer, die für Ihr Apple-Konto steht, und ein Token zum Beenden der Verbindung. Von der Nummer speichert unser Server nur einen Teil eines nicht umkehrbaren Hashwerts.
- Das Spiel benötigt eine Internetverbindung. Ihr Fortschritt wird auf Ihrem Gerät und auf unserem Spielserver gespeichert, damit er auf einem neuen Gerät wiederhergestellt und auf Betrug geprüft werden kann.
- Unser Server prüft hochgeladenen Fortschritt auf Betrug. Wirkt etwas ungewöhnlich, wird Ihr Fortschritt auf den letzten geprüften Spielstand zurückgesetzt, und Sie sehen eine Warnung. Kein Konto wird automatisch gesperrt: Eine Person sieht sich zuerst die Aufzeichnung an und entscheidet. Sie können per E-Mail mit der im Hinweis angezeigten Fallnummer Einspruch einlegen.
- Käufe werden von Google Play abgewickelt. Wir prüfen jeden Kauf bei Google und bewahren Bestellunterlagen auf. Ihre Kartendaten sehen wir nie.
- Werbung wird von Google AdMob ausgeliefert, das Gerätedaten erfassen kann (Abschnitt 5).
- Wir setzen kein Analyse-SDK ein und verkaufen keine personenbezogenen Daten.
- Ranglisten sind freiwillig. Wenn Sie mitmachen, sehen andere Spieler den von Ihnen gewählten Namen und Ihre Punktzahl. Sie können jederzeit wieder aussteigen.
- Sie können Ihr Konto im Spiel löschen: Mehr > Einstellungen > Konto löschen (More > Settings > Delete account).

## 2. Daten, die wir verarbeiten

| Daten | Zweck | Speicherort |
|---|---|---|
| Kennung des Google-Play-Games- oder Google-Kontos, die bei der Anmeldung empfangen wird, und die damit verknüpfte Unity-Spieler-ID | Anmeldung, Wiederherstellung Ihres Fortschritts, Support (die Spieler-ID wird in den Einstellungen angezeigt) | Unity Authentication |
| Anmeldung mit Apple, nur wenn Sie sie nutzen: ein Teil des nicht umkehrbaren Hashwerts Ihrer Apple-Benutzernummer | Dasselbe Spiel für dasselbe Apple-Konto öffnen | Unity Authentication |
| Anmeldung mit Apple, nur wenn Sie sie nutzen: ein Token von Apple | Die Verbindung mit Apple beenden, wenn Sie Ihr Konto löschen | Unity Cloud Save (ein Bereich, den nur unser Server lesen kann) |
| Anmeldung mit Apple, nur auf dem iPhone: Ihre Apple-Benutzernummer | Beim Start des Spiels prüfen, ob Sie die Verbindung nicht beendet haben | Nur auf Ihrem Gerät |
| Spielstand: Fortschritt, Spielwährungen, Gegenstände, Kaufansprüche, ein Protokoll der Chip-Gutschriften, Spielzeit- und Uhrzeitprüfungen | Cloud-Speicherung und Wiederherstellung, Betrugserkennung | Ihr Gerät und Unity Cloud Save (ein Bereich, in den Spieler nicht direkt schreiben können) |
| Geräteprüfung: ob Sie auf Android oder iPhone spielen und, nur unter Android, der Fingerabdruck (SHA-256) des Signaturzertifikats der App und der Name des App-Stores, über den das Spiel installiert wurde | Erkennung veränderter oder inoffizieller Kopien des Spiels | Im Spielstand |
| Gerätesitzung: eine App-Installations-ID (ein bei der Installation des Spiels erzeugter Zufallswert, keine Hardware-ID) und der Modellname des Geräts | Damit ein Konto jeweils nur auf einem Gerät spielt und Ihnen angezeigt wird, auf welchem Gerät gespielt wird (App-Funktionalität, Sicherheit) | Ihr Gerät (nur die Installations-ID) und Unity Cloud Save (ein Bereich, in den Spieler nicht direkt schreiben können) |
| Betrugsprüfungsdaten: Art und Zeitpunkt festgestellter Verstöße, Anzahl der Verwarnungen, Sperrstatus, höchste beobachtete Einkommensrate, wichtige Werte Ihrer letzten 20 Uploads (Geld, Chips, Spielzeit) | Fairplay, Kontosperrung | Unity Cloud Save |
| Betrugsprüfungsfall, nur wenn ein Spielstand ungewöhnlich wirkt: Spieler-ID, wichtige Werte von etwa 20 Uploads davor und bis zu 10 danach, die Chip-Einträge dieses Uploads, Käufe und abgeholte Belohnungen der 48 Stunden davor (Produkt und Zeitpunkt), App-Version, Installationsquelle, Anfang des Signaturzertifikats, Gerätemodell und ein Teil der Sitzungs-ID, unsere Entscheidung und eine Notiz | Damit eine Person vor einer Entscheidung prüfen kann, was geschah, und Fehler korrigiert werden | Unity Cloud Save (ein Bereich, den nur unser Server lesen kann) |
| Kaufdaten: Produkt, Bestell-ID, Kaufzeitpunkt, ein Einweg-Hash des Kauf-Tokens, Prüfergebnis | Einmalige Auslieferung von Käufen, Betrugsprävention, Bearbeitung von Rückerstattungen | Unity Cloud Save und Cloud Code. Das Kauf-Token wird nur zur Überprüfung des Kaufs an Google Play gesendet; wir speichern nur dessen Hash. |
| Live-Ops-Daten: eingelöste Gutscheine, von Ihnen abgeholte Nachrichten und Event-Belohnungen | Einmalige Auslieferung von Belohnungen | Unity Cloud Save |
| Ranglisten, nur wenn Sie mitmachen: der von Ihnen gewählte Name (es muss nicht Ihr echter sein), Ihre Tages- und Wochenpunkte, Ihre Plätze und Belohnungen | Ranglisten anzeigen, Belohnungen ausliefern, Punkte auf Betrug prüfen. **Andere Spieler sehen Ihren Namen und Ihre Punktzahl.** Ihr Konto und Ihre Spieler-ID sehen sie nicht | Unity Cloud Save (ein Bereich, in den nur unser Server schreiben kann) |
| Einstellungen: Sprache, Lautstärke, Vibration, Bildrate | Speichern Ihrer Einstellungen | Nur auf Ihrem Gerät |
| iPhone-Testversion (TestFlight): Absturzprotokolle, wie oft Sie die Testversion nutzen, Gerätemodell und iOS-Version sowie Feedback und Screenshots, die Sie senden | Fehler finden und beheben | Apple erhebt diese Daten und zeigt sie uns in App Store Connect |

**Was wir nicht erheben:** Ihre Telefonnummer, Kontakte, Ihren genauen Standort, Fotos oder Mikrofon- bzw. Kameradaten. Ihr Name und Ihre E-Mail-Adresse werden weder im Spiel noch in Ihrem Spielstand gespeichert; sie werden nur im Anmeldetoken übermittelt, wenn Sie Ihr Google-Konto verwenden (Abschnitt 1). Apple fragen wir nicht danach. Wenn Sie über den öffentlichen TestFlight-Link am iPhone-Test teilnehmen, sehen wir weder Ihren Namen noch Ihre E-Mail-Adresse, es sei denn, Sie geben Ihre E-Mail-Adresse beim Senden von Feedback an.

Bilder, die Sie mit der Fototaste im Spiel aufnehmen, entstehen auf Ihrem Gerät und werden in dessen Galerie (auf dem iPhone in der App „Fotos“) gespeichert. Sie verlassen Ihr Gerät nur, wenn Sie auf „Teilen“ tippen, und gehen an die App, die Sie auswählen; wir erhalten sie nicht.

## 3. Dienstleister
- **Unity Technologies** (Unity Gaming Services: Authentication, Cloud Save, Cloud Code) betreibt in unserem Auftrag unseren Spielserver und speichert die Daten aus Abschnitt 2.
- **Google** stellt die Anmeldung über Google Play Games und das Google-Konto, Google Play Billing und die Kaufprüfung (Google Play Developer API) sowie AdMob-Werbung bereit.
- **Apple** stellt die Anmeldung mit Apple und für die iPhone-Testversion TestFlight bereit. In TestFlight erhebt Apple Absturzprotokolle, Nutzungsinformationen und Ihr Feedback und gibt sie an uns weiter. Einzelheiten: [TestFlight und Datenschutz (Englisch)](https://www.apple.com/legal/privacy/data/en/test-flight/).
- **GitHub** (GitHub Pages) hostet unsere Webseiten. Eine davon bringt Sie nach der Anmeldung mit Apple unter Android zurück ins Spiel. Wie bei jeder Webanfrage wird dadurch Ihre IP-Adresse für GitHub sichtbar. Der Anmeldecode von Apple wird nicht an GitHub gesendet, und die Seite speichert nichts.
- **Google Firebase Cloud Messaging** (nur Android) stellt Hinweise des Entwicklers zu, aber nur wenn Sie Nachrichten-Benachrichtigungen eingeschaltet haben. Ihr Telefon erhält ein Firebase-Registrierungstoken und tritt einem Thema für Ihre Sprache bei; Google speichert dieses Token, um die Hinweise zuzustellen. Wir erhalten es nicht, und sonst wird nichts über Sie gesendet. Schalten Sie die Benachrichtigungen aus, verlässt das Telefon das Thema.
- **Zeitprüfung:** Um Betrug durch Uhrmanipulation zu verhindern, liest das Spiel die aktuelle Uhrzeit aus dem Antwort-Header einer Google- oder Cloudflare-Webadresse. Wie bei jeder Webanfrage wird dadurch Ihre IP-Adresse für diese Anbieter sichtbar; es werden keine Spieldaten gesendet, und wir erhalten dadurch nichts.

Jeder Anbieter verarbeitet Daten nach seiner eigenen Datenschutzerklärung und seinen eigenen Bedingungen. Wir geben Daten nur insoweit an sie weiter, wie es für die oben genannten Zwecke erforderlich ist.

## 4. Zahlungen
In-App-Käufe werden von Google Play Billing nach der Datenschutzerklärung von Google abgewickelt. Wir erhalten nie Ihre Karten- oder Zahlungsdaten. In der iPhone-Version gibt es derzeit keine Käufe. Die virtuelle Währung („Chips“) und das Spielgeld haben keinen realen Wert und können nicht in Geld umgetauscht werden. Wird ein Kauf erstattet oder storniert, können die dadurch gelieferten Gegenstände aus dem Spiel entfernt werden.

## 5. Werbung
**Derzeit ist die Werbung geschlossen:** Seit Version 1.1.0 (Build 17) startet das Spiel den Werbedienst nicht. Dieser Abschnitt gilt daher nur für ältere Versionen und für die Zeit, nachdem wir die Werbung wieder öffnen. Vorher sagen wir es im Spiel oder auf der Store-Seite.

Wir zeigen Belohnungswerbung über Google AdMob an. Google kann nach seinen eigenen Richtlinien Folgendes erheben: die Werbe-ID Ihres Geräts, Geräte- und Betriebssysteminformationen, IP-Adresse, ungefähren Standort und Daten zur Interaktion mit Anzeigen. Mit den „werbefreien“ Käufen erhalten Sie Werbebelohnungen, ohne Werbung ansehen zu müssen.

**Ihre Wahlmöglichkeiten:**
- **Android:** Einstellungen > Google > Werbung (oder Einstellungen > Datenschutz > Werbung): Werbe-ID zurücksetzen oder löschen und der Personalisierung von Werbung widersprechen.
- **EWR/Vereinigtes Königreich:** Wo erforderlich, zeigen wir ein Einwilligungsformular (Google UMP) an. Sie können Ihre Auswahl jederzeit unter Mehr > Einstellungen > „Datenschutz / Werbe-Einwilligung“ (More > Settings > "Privacy / Ad consent") ändern oder uns kontaktieren.

## 6. Speicherdauer und Löschung
- **Konto, Spielstand und Betrugsprüfungsdaten:** werden aufbewahrt, solange Ihr Konto besteht. Wenn Sie Ihr Konto löschen (Mehr > Einstellungen > Konto löschen (More > Settings > Delete account) oder per E-Mail an uns), wird Ihr Unity-Konto gelöscht, und Unity löscht die damit verknüpften Daten, einschließlich Ihres Cloud-Spielstands, nach dem Löschverfahren von Unity. Das Spiel entfernt außerdem seine Kopie von Ihrem Gerät. Die Löschung ist endgültig: Chips, Haustiere und andere Gegenstände dieses Kontos können nicht wiederhergestellt werden.
- **Anmeldung mit Apple:** Der Hashwert und das Token werden aufbewahrt, solange Ihr Konto besteht. Wenn Sie Ihr Konto im Spiel löschen, bitten wir Apple, die Verbindung zu beenden, und löschen das Token. Gelingt das nicht oder haben Sie die Löschung per E-Mail verlangt, beenden Sie die Verbindung bitte selbst: account.apple.com > Anmeldung und Sicherheit > Mit Apple anmelden. Dort können Sie sie auch jederzeit beenden.
- **TestFlight (iPhone-Testversion):** Apple bewahrt Ihr Feedback ein Jahr lang auf, Absturzprotokolle und Nutzungsinformationen bis zur Lösung der Probleme, jeweils nach den eigenen Datenschutzbestimmungen.
- **Ranglisten:** Wenn Sie die Rangliste verlassen oder Ihr Konto löschen, werden Ihr Name und Ihre Punkte aus den Tabellen der noch offenen Tage und Wochen entfernt. Ihre eigenen Einträge werden bereinigt, wenn Ihre Rangliste das nächste Mal geöffnet oder aktualisiert wird: Tagespunkte nach etwa 3 Wochen, Ergebnisse nach 30 Tagen, Wochensummen nach etwa 5 Wochen. Die Tabellen einer Woche werden etwa 4 Wochen später gelöscht. Namen, die gegen unsere Regeln verstoßen, können wir entfernen.
- **Betrugsprüfungsfälle:** Sobald seit dem letzten Eintrag 90 Tage vergangen sind, werden sie gelöscht, wenn unsere Fallliste das nächste Mal geöffnet oder aktualisiert wird. Sie werden getrennt von Ihrem Konto gespeichert; das Löschen des Kontos entfernt sie daher nicht sofort. Sie können uns bitten, sie zu löschen.
- **Kaufdaten** (Bestell-ID, Produkt, Zeitpunkt, Erstattungsstatus): werden 5 Jahre lang aufbewahrt, auch nach der Kontolöschung, wie es für Aufzeichnungen über Verträge, Zahlung und Lieferung nach dem koreanischen Gesetz zum Verbraucherschutz im elektronischen Geschäftsverkehr (Act on Consumer Protection in Electronic Commerce) erforderlich ist. Aufzeichnungen über Verbraucherbeschwerden oder Streitigkeiten werden 3 Jahre lang aufbewahrt. Danach werden sie gelöscht.
- **Einstellungen auf Ihrem Gerät:** werden entfernt, wenn Sie das Spiel deinstallieren.

## 7. Ihre Rechte
Je nachdem, wo Sie leben, haben Sie möglicherweise Rechte auf Auskunft, Berichtigung, Löschung, Einschränkung oder Übertragbarkeit Ihrer personenbezogenen Daten, auf Widerspruch gegen die Verarbeitung und auf Widerruf der Einwilligung:
- **EU/Vereinigtes Königreich (DSGVO/GDPR):** die oben genannten Rechte sowie das Recht, sich bei Ihrer Datenschutzbehörde zu beschweren. Wir verarbeiten Spiel- und Kontodaten, um das von Ihnen gewünschte Spiel bereitzustellen (Vertrag), und Betrugsprüfungs- und Kaufdaten für Fairplay, Betrugsprävention und die gesetzliche Aufbewahrung von Unterlagen (berechtigte Interessen und rechtliche Verpflichtung).
- **Kalifornien (CCPA/CPRA):** das Recht auf Auskunft, Löschung und Berichtigung sowie das Recht, dem „Verkauf“ oder der „Weitergabe“ personenbezogener Informationen zu widersprechen. Wir verkaufen keine personenbezogenen Daten; unser Werbeanbieter kann Werbedaten „weitergeben“, und Sie können dem wie in Abschnitt 5 beschrieben widersprechen.
- **Korea (PIPA):** das Recht auf Auskunft, Berichtigung, Löschung und Aussetzung der Verarbeitung Ihrer personenbezogenen Informationen.

Sie können Ihr Konto selbst in den Einstellungen löschen. Für alles Weitere kontaktieren Sie uns unter onemoreboxplz@gmail.com und geben Sie die in den Einstellungen angezeigte Spieler-ID an. Wir antworten innerhalb der gesetzlich vorgeschriebenen Frist.

## 8. Internationale Übermittlungen
Unity, Google, Apple und GitHub können Daten in anderen Ländern als Ihrem eigenen verarbeiten (zum Beispiel in den Vereinigten Staaten oder in EU-Ländern). Sie sehen nach ihren eigenen Bedingungen Garantien vor, etwa Standardvertragsklauseln.

## 9. Sicherheit
Daten werden über verschlüsselte Verbindungen zu den Servern von Unity übertragen. Spielstände sind gegen Manipulation versiegelt, und der Server hält die maßgebliche Kopie in einem Bereich, in den Spieler nicht schreiben können. Keine Methode ist zu 100 % sicher; daher können wir keine absolute Sicherheit garantieren.

## 10. Kinder
Dieses Spiel richtet sich an ein allgemeines Publikum und nicht an Kinder unter 13 Jahren (COPPA) bzw. unter 14 Jahren in Korea. Wir erheben wissentlich keine personenbezogenen Daten von ihnen. Wenn Sie glauben, dass Daten eines Kindes zu uns gelangt sind, kontaktieren Sie onemoreboxplz@gmail.com, und wir werden sie löschen.

## 11. Änderungen dieser Erklärung
Wir können diese Erklärung aktualisieren. Wir ändern dann das Datum des Inkrafttretens und weisen bei wesentlichen Änderungen im Spiel oder auf der Store-Seite darauf hin.

## 12. Kontakt
One More Box — onemoreboxplz@gmail.com — 3-105, 12, Gaya-daero 284beon-gil, Sasang-gu, Busan, Republic of Korea
