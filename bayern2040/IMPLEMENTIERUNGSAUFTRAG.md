# BAYERN 2040 — Technischer Implementierungsauftrag

**Version:** 1.0  
**Stand:** 1. Dezember 2026  
**Status:** Architekturentscheidung getroffen; Umsetzung freigegeben als technischer Projektauftrag  
**Repository:** `HPGHuber/woda-democracy-os`  
**Bestehendes Frontend:** Vercel-Projekt `bayern2040`  
**Öffentliche Startseite:** https://bayern2040.vercel.app

## 1. Verbindliche Architekturentscheidungen

| Bereich | Entscheidung |
|---|---|
| Beteiligungsplattform | Decidim, eigenständige Ruby-on-Rails-Anwendung |
| Identität | Gestuft: öffentliche Lesbarkeit, E-Mail-verifiziertes Konto, optionale/zweckgebundene Berechtigungsprüfung |
| Hosting | EU-Rechenzentrumsregion; EU-Datenhaltung, EU-Backups und vertraglich geprüfte Unterauftragsverarbeiter |
| Frontend / Einstieg | Bestehendes statisches Vercel-Projekt bleibt erhalten |
| Quellcode | GitHub, öffentlich und versioniert |
| Datenbank | PostgreSQL |
| Hintergrundjobs / Cache | Redis-kompatibler Dienst |
| Dateispeicher | EU-Objektspeicher |
| Sprache | Deutsch als Standardsprache; weitere Sprachen später |
| Governance | Unabhängige, überparteiliche zivilgesellschaftliche Initiative; keine amtliche Stelle |

**Wichtige Systemgrenze:** Decidim ist eine Ruby-on-Rails-Anwendung. Sie wird nicht als Vercel-Serverless-Anwendung betrieben. Vercel hostet weiterhin die öffentliche Informations- und Einstiegsseite. Decidim läuft als dauerhaft verfügbarer Containerdienst bzw. Rails-Hosting in einer EU-Region.

## 2. Zielbild / Komponenten

1. **Vercel – öffentliche Website:** Projektidee, Verfahrensregeln, Status, Kontakt, FAQ und Einstieg in die Beteiligung.
2. **Decidim – Beteiligung:** Verfassungsprozess, Vorschläge, Kommentare, Änderungsanträge, Versammlungen, Umfragen und Ergebnisdokumentation.
3. **PostgreSQL – Primärdatenbank:** Decidim-Konten, Inhalte, Berechtigungen und Prozessdaten.
4. **Redis – Jobs und Cache:** Hintergrundaufgaben, E-Mail-Warteschlange und Cache gemäß Decidim-Deployment.
5. **EU-Objektspeicher:** Anhänge und Medien, private Dateien nicht öffentlich ausliefern.
6. **SMTP-Dienst:** Verifizierungs-, Benachrichtigungs- und System-E-Mails.
7. **Monitoring / Backups:** Verfügbarkeit, Fehler, Sicherheitsereignisse, verschlüsselte Backups und Wiederherstellungstests.

### Domain-Konzept

- Öffentlicher Einstieg: `bayern2040.vercel.app` (bestehend)
- Beteiligungsinstanz: `mitmachen.<freigegebene-Projektdomain>`
- Vercel-Link/Button „Jetzt mitdiskutieren“ führt zur Decidim-Instanz.
- Eine eigene Domain ist vor DNS-Konfiguration durch den Projektträger bereitzustellen. Bis dahin keine Domain erfinden oder umleiten.

## 3. Hosting- und Infrastrukturauftrag

### 3.1 Auswahlkriterien

Der Hostinganbieter muss vor Beauftragung nachweisbar bieten:

- Rechenzentrumsstandort in der EU und auswählbare EU-Region;
- Auftragsverarbeitungsvertrag (Art. 28 DSGVO);
- transparente Liste der Unterauftragsverarbeiter;
- dokumentierte Speicherorte für Primärdaten, Backups, Logs und Objektdateien;
- TLS, verschlüsselte Datenträger und verschlüsselte Backups;
- private Netzwerkverbindungen zwischen App, Datenbank, Redis und Objektspeicher;
- automatisierte Sicherheitsupdates bzw. geregeltes Patchmanagement;
- Exportierbarkeit und Exit-/Migrationsmöglichkeit.

Anbieter können anhand dieser Kriterien verglichen werden (z. B. EU-Angebote von Hetzner, OVHcloud oder Scaleway); die Nennung ist keine bereits erfolgte Auswahl oder Beauftragung.

### 3.2 Laufzeitdienste

Produktionsumgebung mindestens mit:

- Decidim Web/Rails-App (mehrere Instanzen nach Lastbedarf);
- Decidim Worker/Job-Prozess;
- PostgreSQL mit automatisierten täglichen Backups und Point-in-Time-Recovery, soweit verfügbar;
- Redis;
- EU-Objektspeicher;
- TLS-fähigem Reverse Proxy / Load Balancer;
- zentralisiertem, zugriffsbeschränktem Monitoring.

Secrets ausschließlich über den Secret Manager des Hostinganbieters verwalten. Keine Zugangsdaten, Tokens oder Produktions-ENV-Dateien in GitHub oder Vercel-Frontend-Variablen committen.

### 3.3 Decidim-Version und Laufzeit

- Zum Implementierungsbeginn die aktuell unterstützte stabile Decidim-Patchversion aus dem offiziellen Release-Kanal verifizieren und exakt pinnen; Ausgangsbasis für die Planung ist die 0.32-Reihe.
- Kompatible Ruby-, Node-, PostgreSQL- und Asset-Toolchain entsprechend der offiziellen Dokumentation festschreiben.
- Lockfiles und Container-Images versionieren; keine unkontrollierten `latest`-Tags in Produktion.
- Vor jedem Upgrade Release Notes, Sicherheitsmeldungen, Datenbankmigrationen und vollständige Backups prüfen.

## 4. Identitäts- und Berechtigungsmodell (gestuft)

**Authentifizierung ist nicht gleich Teilnahmeberechtigung.** Ein Login beweist nicht automatisch eine besondere rechtliche Stimmberechtigung.

### Stufe 0 – Öffentlichkeit
- Alle können veröffentlichte Inhalte, Prozessstände, Regeln und Ergebnisse ohne Login lesen.
- Keine Registrierung erforderlich.

### Stufe 1 – Offenes Beteiligungskonto
- Registrierung mit E-Mail-Adresse und Passwort oder unterstütztem Authentifizierungsanbieter.
- E-Mail-Verifizierung, sichere Passwortspeicherung, Rate-Limits, Schutz vor automatisierten Anmeldungen.
- Teilnahme an ausdrücklich offenen Diskussionen und Einreichung von Vorschlägen.
- Nur erforderliche Profildaten erheben; keine Ausweisnummer oder Geburtsdaten standardmäßig speichern.

### Stufe 2 – Zweckgebundene Berechtigungsprüfung
- Für einzelne Prozesse kann eine zusätzliche Berechtigung definiert werden (z. B. Wohnsitzbezug, Alter oder Mitgliedschaft), sofern dafür eine nachvollziehbare Rechts- und Verfahrensgrundlage besteht.
- Decidim Authorizations / Verifications verwenden; Berechtigung pro Prozess und Zweck festlegen.
- Bevorzugt nur das Ergebnis bzw. ein minimiertes Attribut speichern („berechtigt: ja/nein“, Prüfzeitpunkt, Prüfmethode), nicht Ausweiskopien oder vollständige Identitätsdaten.
- Manuelle Prüfung nur mit klarer Zuständigkeit, Zugriffsbeschränkung, Löschfrist und dokumentiertem Einspruchsweg.
- EUDI-Wallet oder andere vertrauenswürdige Identitätsnachweise nur nach gesonderter technischer, rechtlicher und Datenschutzprüfung integrieren.

### Stufe 3 – Amtliche Verfahren (nicht Teil dieses Releases)
- Keine Behauptung, Decidim-Abstimmungen seien amtliche Wahlen, Volksentscheide oder rechtsverbindliche Verfassungsänderungen.
- Keine staatliche Bayern-ID-, BayernID-, AusweisApp- oder EUDI-Integration ohne Vereinbarung mit zuständigen Stellen und unabhängige Sicherheitsprüfung.
- Für amtliche Stimmberechtigung sind gesetzliche Voraussetzungen und offizielle Verfahren maßgeblich.

**Terminologie:** Keine „Bayerische Staatsbürgerschaft“ als bestehende Staatsangehörigkeit abfragen oder behaupten. Stattdessen freiwillige Angaben wie „Wohnsitz in Bayern“ oder „persönlicher Bezug zu Bayern“ sowie gesonderte, verfahrensbezogene Berechtigungsmerkmale verwenden.

## 5. Decidim-Konfiguration – erster Beteiligungsraum

Organisation:
- Name: BAYERN 2040 – Verfassungskonvent
- Beschreibung: unabhängige, überparteiliche zivilgesellschaftliche Initiative für einen offenen Dialog über die Zukunft der Bayerischen Verfassung.
- Standardlocale: Deutsch
- Öffentliche Lesbarkeit: aktiviert
- Selbstregistrierung: aktiviert erst nach Datenschutz- und Betreiberfreigabe
- Administratorrechte: mindestens zwei namentlich benannte, verantwortliche Personen; MFA soweit unterstützt
- Moderationsregeln, Meldeweg und Beschwerdeverfahren veröffentlichen.

Ersten Beteiligungsprozess anlegen:

**„BAYERN 2040 – Bürgerdialog zur Zukunft der Verfassung“**

Phasen:
1. Informieren und Fragen stellen
2. Verfassungsartikel diskutieren
3. Vorschläge und Änderungsanträge einreichen
4. Arbeitsgruppen und öffentliche Versammlungen
5. Unverbindliche Konsultation / Priorisierung
6. Öffentliche Auswertung und Abschlussbericht

Erste Themenräume:
- Grundrechte und digitale Rechte
- Direkte und deliberative Demokratie
- Transparenz und digitaler Staat
- Gemeinwohl, Wirtschaft und soziale Sicherheit
- Natur-, Klima- und Tierschutz
- Bayern in Europa und internationale Zusammenarbeit
- Verfassungsänderungsverfahren und Rechtsstaatlichkeit

Jede Änderung am Verfassungstext muss Version, Autorenschaft (unter den gewählten Sichtbarkeitseinstellungen), Begründung, Zeitstempel und Moderationsstatus nachvollziehbar dokumentieren. Minderheitenpositionen und Gegenargumente dürfen nicht aus dem Ergebnisbericht verschwinden.

## 6. Vercel-Frontend – erforderliche Änderungen

Bestehendes Projekt und bestehende URL erhalten. Keine bestehende öffentliche Seite entfernen.

Auf der Startseite:
- Primärer CTA: „Am Bürgerdialog teilnehmen“ → Decidim-URL aus öffentlicher Konfiguration.
- Sekundärer CTA: „Verfassungsentwurf lesen“ → öffentliches Verfassungsarchiv.
- Bereich „So funktioniert die Beteiligung“ mit den drei Identitätsstufen.
- Klarer Hinweis: unabhängige zivilgesellschaftliche Initiative, kein amtliches Angebot.
- Klarer Hinweis: Online-Konsultationen sind nicht rechtsverbindlich.
- Datenschutzhinweise, Impressum, Kontakt und Verfahrensregeln erst nach Freigabe des verantwortlichen Trägers veröffentlichen.
- Keine funktionslose oder nur scheinbar aktive Anmeldung auf Vercel; Konten werden ausschließlich über Decidim geführt.

Technische Umsetzung:
- Decidim-Zieladresse als serverseitige bzw. öffentliche Build-Konfiguration verwalten, nicht mehrfach im HTML hardcoden.
- Externe Links sicher konfigurieren; keine Tokens oder privaten Daten an den Browser ausgeben.
- Bestehendes Vercel-Projekt `bayern2040` und GitHub-Deployment-Verbindung beibehalten.
- Preview-Deployments dürfen niemals auf Produktionsdaten zugreifen.

## 7. Sicherheit, Datenschutz und Betrieb

Vor Aktivierung echter Nutzerregistrierungen zwingend:
- Verantwortlichen Rechtsträger und Datenschutzkontakt benennen;
- Datenschutzhinweise, Impressum, Nutzungs- und Moderationsregeln freigeben;
- Datenfluss- und Löschkonzept erstellen;
- Rechtsgrundlagen und Zweckbindung je Datenkategorie dokumentieren;
- Auftragsverarbeitungsverträge und Unterauftragsverarbeiter prüfen;
- Rollen- und Rechtekonzept, MFA für Admins, Audit-Logging und Incident-Prozess einrichten;
- Backup-Wiederherstellung testen;
- Penetrations-/Sicherheitsprüfung vor breiter Öffnung durchführen;
- Barrierefreiheit mindestens nach WCAG 2.2 AA als Projektziel testen;
- Cookie-/Tracking-Konfiguration datensparsam und rechtskonform gestalten.

Mindestbetrieb:
- tägliche verschlüsselte Datenbank-Backups;
- regelmäßige verschlüsselte Datei-/Objekt-Backups;
- dokumentierter Restore-Test vor Launch und danach regelmäßig;
- Monitoring für HTTP-Fehler, Queue-Lag, Datenbankkapazität, Zertifikate und Backup-Erfolg;
- Security-Updates mit definiertem Wartungsfenster;
- dokumentierter Incident- und Kommunikationsplan.

## 8. CI/CD und Repository-Struktur

Empfohlene Ergänzung im bestehenden Repository:

```text
bayern2040/
  index.html                 # bestehende Vercel-Einstiegsseite
  README.md
  IMPLEMENTIERUNGSAUFTRAG.md
  docs/
    governance.md
    privacy-data-map.md
    participation-rules.md
    operations-runbook.md
  decidim/
    README.md                # Deployment- und Konfigurationshinweise
    compose.yaml             # erst nach Hostingentscheidung
    .env.example             # ausschließlich Variablennamen/Platzhalter
```

CI-Pipeline:
1. Linting und statische Prüfung der Vercel-Seite.
2. Dependency- und Secret-Scanning.
3. Container-Build für Decidim mit gepinnten Versionen.
4. Testmigration gegen eine Wegwerf-Testdatenbank.
5. Automatisierte Smoke-Tests der Login-, Autorisierungs- und Beteiligungsabläufe.
6. Deployment in Staging.
7. Freigabe durch verantwortliche Maintainer.
8. Produktionsdeployment und anschließende Healthchecks.

Produktionsdaten dürfen nie in Pull-Request- oder Preview-Umgebungen kopiert werden.

## 9. Umsetzungsphasen und Abnahmekriterien

### Phase A – Vorbereitungen
- [ ] Verantwortlichen Träger / Betreiber benannt
- [ ] Domain und Kontaktadresse freigegeben
- [ ] EU-Hostinganbieter anhand der Kriterien ausgewählt
- [ ] AV-Vertrag und Datenstandorte geprüft
- [ ] Decidim-Version und Betriebsmodell gepinnt

**Gate A:** Keine echte Registrierung vor Abschluss der Betreiber- und Datenschutzfreigabe.

### Phase B – Technischer MVP
- [ ] Decidim-Staging in EU-Region erreichbar
- [ ] PostgreSQL, Redis, Worker, SMTP und EU-Dateispeicher funktionieren
- [ ] TLS und Admin-MFA eingerichtet
- [ ] Deutsche Sprache und BAYERN-2040-Organisation konfiguriert
- [ ] Vercel-CTA führt korrekt zur Staging-/Produktivinstanz
- [ ] Backups und Wiederherstellung nachgewiesen

**Gate B:** Staging-Abnahme mit Testkonten und synthetischen Daten.

### Phase C – Beteiligungs-MVP
- [ ] Öffentliche Lesbarkeit ohne Login
- [ ] E-Mail-verifizierte Registrierung
- [ ] Vorschläge, Kommentare und Änderungsanträge
- [ ] Moderation und Melde-/Beschwerdeweg
- [ ] Prozessphasen und Themenräume
- [ ] nachvollziehbare Versions- und Ergebnisdokumentation
- [ ] Barrierefreiheits- und Sicherheitstests

**Gate C:** Betreiber-, Datenschutz- und Sicherheitsfreigabe vor Öffnung für echte Nutzerdaten.

### Phase D – Öffentlicher Pilot
- [ ] begrenzter Pilot mit klarer Teilnehmerinformation
- [ ] Monitoring, Support und Incident-Prozess aktiv
- [ ] Transparenzbericht und Pilot-Auswertung
- [ ] Verbesserungen vor bayernweiter Bewerbung

## 10. Explizit nicht Bestandteil des MVP

- keine amtliche Wahl oder Volksabstimmung;
- keine automatische Feststellung einer „bayerischen Staatsbürgerschaft“;
- keine Speicherung von Ausweiskopien als Standard;
- keine Blockchain oder öffentliche Veröffentlichung personenbezogener Abstimmungsdaten;
- keine Liquid-Feedback-Integration im ersten Release; spätere Integration nur nach Architektur- und Datenschutzprüfung;
- keine EUDI-/BayernID-Integration ohne zuständige Partner und Freigabe;
- keine öffentliche Nutzerzahl oder Unterstützerzahl ohne belastbare Messung.

## 11. Definition of Done

Der Auftrag gilt erst als umgesetzt, wenn:
1. die Decidim-Instanz in einer vertraglich geprüften EU-Hostingumgebung läuft;
2. die Vercel-Seite korrekt und transparent auf Decidim verweist;
3. die gestufte Identitäts- und Berechtigungslogik getestet ist;
4. Betreiber, Datenschutz, Impressum und Teilnahmebedingungen freigegeben sind;
5. Backup-/Restore-, Monitoring- und Sicherheitsprüfungen erfolgreich sind;
6. der Pilot ohne amtliche oder rechtliche Überversprechen öffentlich gestartet werden kann.

## 12. Offizielle technische Referenzen

- Decidim Dokumentation: https://docs.decidim.org/
- Decidim manuelle Installation: https://docs.decidim.org/en/develop/install/manual.html
- Decidim Deployment: https://docs.decidim.org/en/develop/develop/deploy.html
- Decidim Quellcode und Authentifizierungs-/Autorisierungsfunktionen: https://github.com/decidim/decidim
- Decidim Releases: https://github.com/decidim/decidim/releases
- Vercel-Projekt: https://vercel.com/

---

**Auftraggeber / Projekt:** BAYERN 2040 – Verfassungskonvent  
**Leitmotiv:** FREIES BAYERN. GEEINTES EUROPA. FRIEDLICHE ERDE.  
**Statusvermerk:** Dieser Implementierungsauftrag dokumentiert die freigegebene Zielarchitektur. Er belegt noch keine Bestellung eines Hostingdienstes, keinen produktiven Decidim-Betrieb und keine Aktivierung einer Registrierung.
