title: Konformität
summary: Wie BYOC Regelwerks-Konformität herstellt und nachweist – Leitlinien, maschinenlesbare Policy-Regeln, benannte CI-Prüfungen mit Umsetzungsstand, Härtungsprüfung am Knoten, Image-Scan, Release-Nachweise und was die Betriebs- und Kryptoprofile garantieren.
group: konzept
order: 190
quelle: Konzepte 65, 66, 68 und 102, Compliance-Stammdaten (Leitlinien, Policy-Regeln, CI-Prüfungen) des Projekt-Repositorys
---

Die Seiten [Compliance-Anforderungen](compliance-anforderungen.html), [Grundschutz-Modellierung](grundschutz.html) und
[Compliance by Design](compliance-by-design.html) beschreiben, **was** die Plattform erfüllen muss und **nach welchen Regeln**
sie entworfen wird. Diese Seite beschreibt die andere Hälfte: **wie Konformität technisch hergestellt und laufend
nachgewiesen wird** – vom Pull Request über das gebaute Image bis zum laufenden Knoten.

> **Hinweis:** Testiert oder zertifiziert wird immer der Betreiber, nicht die Software. Die Plattform liefert sichere
> Voreinstellungen, Prüfungen und maschinenlesbare Nachweise, die ein Betreiber in sein ISMS übernehmen kann. Diese Seite ist
> keine Rechtsberatung.

## Die Nachweiskette

Jede Anforderung durchläuft dieselbe Kette. Ein Glied ohne Nachfolger gilt als Lücke.

| Stufe | Inhalt | Form |
|---|---|---|
| Regelwerk | C5:2026, ISO/IEC 27001/27017, Grundschutz++, CRA, NIS2, DSGVO, BSI TR-02102 und TR-03183 | Quellen mit Versionsangabe |
| Anforderung | `REQ-<Block>-<Nr>` mit Priorität und betroffenen Komponenten | Anforderungskatalog |
| Leitlinie | CBD-01 bis CBD-36, je mit Prüfart | strukturierte Daten |
| Prüfung | Policy-Regeln `CP-…` und benannte CI-Prüfungen CI-01 bis CI-20 | Regeln als Daten, automatische Läufe |
| Nachweis | Prüfbericht je Lauf, Härtungsbericht je Image und Knoten, SBOM, Signaturen | maschinenlesbar, später auch als OSCAL |

Zwei Grundsätze halten die Kette zusammen: **„Nachweis gehört zur Funktion“** – eine Funktion gilt erst als umgesetzt, wenn
sie einen automatisch erzeugbaren Nachweis liefert – und **„Abweichungen sind Objekte, keine Kommentare“**: Wo eine Regel
bewusst unterschritten wird, steht ein Eintrag im Abweichungsregister mit Begründung, Kompensation, Freigabe und Frist.
Eine Prüfung, die eine Abweichung findet, für die kein gültiger Registereintrag existiert, schlägt fehl. Läuft eine Frist ab,
schlägt sie ebenfalls fehl.

## Leitlinien Compliance by Design

Die 36 Architekturleitlinien sind auf der Seite [Compliance by Design](compliance-by-design.html) ausführlich beschrieben.
Für die Konformität sind vor allem diese Eigenschaften wichtig:

- **Secure by Default:** Der Auslieferungszustand ist die sicherste Einstellung, die ohne Zusatzhardware betreibbar ist. Jede
  Lockerung ist eine auditierte API-Aktion.
- **Homelab-Fallback:** Keine Sicherheitsfunktion darf nur mit Rechenzentrumsinfrastruktur sicher sein. Wo das nicht geht,
  gibt es einen dokumentierten sicheren Ersatz – oder eine ausdrücklich gekennzeichnete, unsicherere Profiloption.
- **Strenger gewinnt, aber konfigurierbar:** Weichen Regelwerke voneinander ab, gilt die strengere Anforderung als
  Voreinstellung, solange sie über ein Profil abschaltbar bleibt.

Die Leitlinien werden zusätzlich **als Daten** gepflegt: je Leitlinie Kurztext, Prüfart und die zuständigen CI-Prüfungen.
Eine eigene Regel stellt sicher, dass **jede Leitlinie mit automatischer Prüfart** (je Pull Request, nächtlich oder je
Release) auf mindestens eine existierende CI-Prüfung verweist. Seit dem 2026-11-13 sind alle Leitlinien zugeordnet; eine
fehlende Zuordnung ist ein Fehler.

## Policy-as-Code

Die Prüfungen gegen Quelltext, Konfiguration und gebaute Artefakte sind als **maschinenlesbare Regeln** formuliert. Jede
Regel nennt, was sie prüft, welche Dateien betroffen sind, mit welcher Schwere (Fehler oder Warnung) sie wirkt und auf welche
Normstellen sie einzahlt: Grundschutz++, IT-Grundschutz-Kompendium 2023, ISO/IEC 27001 Anhang A, CIS bzw. ANSSI,
BSI-Richtlinien, dazu Leitlinie, CI-Prüfung und Anforderungs-ID. Derzeit gibt es 37 Regeln in fünf Gruppen:

| Gruppe | Regeln | Was geprüft wird (Auswahl) |
|---|---|---|
| Kryptografie (`CP-CRY`) | 9 | Standardprofil ist `bsi-strict`; hybride Post-Quanten-Gruppe zuerst; TLS-Endpunkte nur TLS 1.3 über den Profil-Provider; keine fest verdrahteten Versionen; Krypto-Primitive nur über die zentrale Krypto-Schnittstelle; nur ein Modul hängt direkt an der Kryptobibliothek; Betriebsprofile `standard-c5`/`erhoeht` nur mit `bsi-strict`; privates Schlüsselmaterial nur an begründeten Stellen und nie in Konsens-Log, Protokollen oder API-Typen |
| Lieferkette (`CP-SUP`, `CP-SEC`) | 7 | verbotene Kryptobibliotheken und schwache Hashfunktionen; nur die offizielle Paketquelle; Advisories, zurückgezogene Versionen, Platzhalter-Versionen und Binärdateien gesperrt; Lizenz-Allowlist ohne Copyleft für gelinkten Code; eingecheckte Lockfiles; SBOM für alle Binaries; `unsafe` standardmäßig verboten; kein privates Schlüsselmaterial im Repository |
| Dienste (`CP-SVC`) | 9 | Basis-Sandboxing aller Plattformdienste; kein Dienst als root außer dem einen Hilfsdienst mit festem Befehlssatz; volle Sandbox und minimale Capabilities für unprivilegierte Dienste; Boot-Dienst ohne Zugriff auf Knotenschlüssel; Ausführen nur aus dem signierten `/usr`; Systemaufruf-Filter; AppArmor-Profile im Modus *enforce* |
| Image (`CP-IMG`) | 9 | minimales Image ohne Login, SSH, sudo und Paketmanager; Secure Boot, signiertes dm-verity und signierte PCR-Richtlinie; Kernel-Härtung über die Kommandozeile; reproduzierbarer Bau mit gepinntem Paket-Snapshot und ohne Netz; Sysctl-Härtungsprofil; Härtungsbericht, OpenSCAP-Scan und SBOM des gebauten Images |
| Stammdaten (`CP-META`) | 3 | Abweichungsregister vollständig und ohne abgelaufene Fristen; Leitlinien-Abdeckung; alle Bezüge (CI-Prüfung, Leitlinie, Anforderung, Grundschutz++-Zitat, Abweichung) existieren |

Jeder CI-Lauf erzeugt daraus einen **Nachweisbericht als JSON**, der Regeln, Ergebnis, Fundstellen und die zugehörigen
CI-Prüfungen verknüpft. Dieser Bericht ist die Vorstufe des geplanten OSCAL-Exports je Release.

## Benannte CI-Prüfungen

Die Leitlinien werden durch 20 benannte Prüfungen abgesichert. Sie laufen je Pull Request (PR), nächtlich (N) oder als
Release-Gate (R). „Teilweise“ heißt: Ein Teil der Prüfung läuft bereits automatisch, der Rest ist in Arbeit.

**Umsetzungsstand: 1. Dezember 2026** – 2 implementiert, 9 teilweise, 9 geplant.

| ID | Prüfung | Stufe | Stand |
|---|---|---|---|
| CI-01 | Parität von API, CLI, MCP und Portal einschließlich Rechte-Parität, Agenten-Akteur und Bestätigung außerhalb des Clients | PR, N | teilweise |
| CI-02 | Sicherheitslint der API-Beschreibung (Recht, Wirkung, Datenklasse, nicht vertrauenswürdige und personenbezogene Felder, Step-up) | PR | teilweise |
| CI-03 | Generierte Mandanten-Isolationstests und Analyse der Autorisierungs-Policies | PR, N | geplant |
| CI-04 | Audit-Vollständigkeit je mutierender Operation | PR | geplant |
| CI-05 | Geheimnis-Hygiene: Scanner, Verbotsregeln, Canary-Lauf, Image-Scan | PR, N, R | teilweise |
| CI-06 | Abhängigkeiten: Lizenzen, Sperrlisten, Quellen, Advisories, Lockfiles | PR | implementiert |
| CI-07 | Krypto-Konformität: Lint inkl. Schlüsselexport, Handshake-Matrix je Profil, Hybrid-Anteil, HSTS | PR, N | teilweise |
| CI-08 | Release-Nachweise: SBOM/CBOM, Signatur, Provenienz, Update-Metadaten, Nachbau | R | teilweise |
| CI-09 | Compliance-Mapping: Abdeckung, Katalog-Pin, Abweichungsregister, OSCAL-Validierung | PR | teilweise |
| CI-10 | Sichere Voreinstellungen der Frischinstallation (Policy-as-Code) | N | teilweise |
| CI-11 | Simulation der Steuerungsebene und Invarianten, u. a. kein privater Schlüssel im Konsens-Log, in Protokollen oder in der API | PR, N | teilweise |
| CI-12 | Fuzzing-Register und nächtlicher Lauf | PR, N | teilweise |
| CI-13 | Regeln für `unsafe` | PR | implementiert |
| CI-14 | Bedrohungsmodell-Lint | PR | geplant |
| CI-15 | Doku-Lint: Pflichtabschnitt „Sicherheit & Compliance“, zitierte IDs existieren | PR | geplant |
| CI-16 | Bestätigungs- und Step-up-Tests | PR | geplant |
| CI-17 | Egress- und Telemetrie-Prüfung einer unkonfigurierten Installation | N | geplant |
| CI-18 | Portal: Content Security Policy ohne Inline-Skripte, kein Mandanten-HTML | PR | geplant |
| CI-19 | Krypto-Löschung ohne Schlüsselrest | N, R | geplant |
| CI-20 | Wiederherstellungsübung: Test-Restore einer Testzelle aus verschlüsseltem Backup ohne lebende Plattform | N | geplant |

Ausnahmen in der Paritätsprüfung (CI-01) sind nur mit einem nachverfolgten Arbeitspaket erlaubt; für ändernde Operationen
sind bis zum MVP keine Ausnahmen zulässig. CI-20 wird Pflicht, sobald die Backup-Funktion der Plattform steht.

## Härtungsprüfung am Knoten

Das OS-Image enthält eine **Härtungsprüfung** (`hardening-check`), die im laufenden System ausgeführt wird – in der CI
im frisch gebauten und in einer virtuellen Maschine gestarteten Image, im Betrieb auf jedem Knoten. Sie umfasst rund
90 Prüfpunkte in den Bereichen Boot und Integrität, Kernel, Sysctl, Module, Einhängepunkte, Dateirechte, Konten und
Login, Software und Dienste, Dienst-Sandboxing sowie Protokollierung. Jede Zeile des Berichts verbindet einen Prüfpunkt mit
der Anforderung (IT-Grundschutz SYS.1.3, Grundschutz++, CIS-Benchmark für Debian), dem Soll, dem gemessenen Ist und einer
Einstufung:

| Einstufung | Bedeutung |
|---|---|
| **PASS** | Soll erfüllt |
| **ABW** | begründete Abweichung: Das Soll wird bewusst nicht erfüllt, die Begründung steht im Bericht, ein gültiger Eintrag im Abweichungsregister ist Pflicht |
| **FAIL** | Soll nicht erfüllt und keine freigegebene Abweichung |
| **N/A** | strukturell nicht anwendbar, etwa Paketmanager-Kontrollen in einem Image ohne Paketmanager |
| **OFFEN** | bekannter offener Punkt, der einem geplanten Arbeitspaket zugeordnet ist |

Die Prüfung endet nur ohne FAIL erfolgreich. Images mit Test- oder Laborprofil erzeugen absichtlich ein FAIL und sind damit
nie auslieferbar. Eine Policy-Regel wertet den Bericht des gebauten Images aus: kein FAIL, und jede ABW-Zeile muss auf einen
Registereintrag passen. Am Knoten ist der Härtungsstand über die API abfragbar.

Eine Einstufung als ABW ist **kein stilles Durchwinken**: Sie setzt eine Freigabe mit Frist voraus und bleibt im Bericht und
im Compliance-Export sichtbar. Für Profiloptionen, die der Betreiber bewusst wählt (siehe unten), steht zusätzlich der Vermerk
„UNSICHER“ in der Ist-Spalte.

## Image-Scan und Image-Nachweise

Neben der eigenen Härtungsprüfung prüft ein **unabhängiges Werkzeug** jedes Image als zweite Meinung: **OpenSCAP** mit den
ComplianceAsCode-Inhalten für Debian 13. Referenzprofil ist **ANSSI-BP-028 „intermediary“** für alle Images; Images für das
Betriebsprofil `erhoeht` werden zusätzlich gegen **„enhanced“** geprüft. Der Scan läuft in einem eigenen Container gegen den
Image-Inhalt und für Laufzeitwerte wie Kernel-Parameter zusätzlich im gestarteten Image. Restbefunde müssen einer
registrierten Abweichung zugeordnet sein, sonst ist das Ergebnis rot.

Jedes Image erhält außerdem eine **SBOM im CycloneDX-Format**, in der jede Komponente Paket-URL, Lizenz, Hash und Lieferant
trägt (Felder nach BSI TR-03183-2), und das Repository wird auf eingechecktes Schlüsselmaterial geprüft. Aufbau und Härtung
des Images beschreibt [OS-Image](os-image.html).

## Release-Signatur und Reproduzierbarkeit

Release-Nachweise sind das Gate vor jeder Veröffentlichung (CI-08):

- **Signatur:** Die Update-Kette der Knoten ist mit Offline-Schlüsseln nach dem TUF-Muster signiert; Knoten prüfen offline
  gegen den im Image eingebetteten Root (siehe [Release-Signatur](release-signatur.html)).
- **Reproduzierbarkeit:** Ein unabhängiger Nachbau in anderen Pfaden und zu anderer Zeit muss bitgleiche Binaries und SBOMs
  liefern; das Image wird aus einem gepinnten Paket-Snapshot ohne Netzzugriff gebaut.
- **SBOM und VEX:** je Komponente CycloneDX und SPDX, dazu VEX-Aussagen zur Ausnutzbarkeit bekannter Schwachstellen (siehe
  [Schwachstellenmanagement](schwachstellenmanagement.html)).
- **Bündel:** Updates werden als signiertes, offline transportierbares Bündel importiert (siehe
  [Release-Bündel](release-buendel.html)).

## Betriebs- und Kryptoprofile {#profile}

Konformität ist nicht für jede Installation gleich streng. Zwei unabhängige Achsen legen fest, welche Garantien gelten. Die
regulierten Betriebsprofile sind nur mit dem Kryptoprofil `bsi-strict` zulässig – das wird im Code validiert.

### Betriebsprofile

| Garantie | `homelab` | `standard-c5` | `erhoeht` |
|---|---|---|---|
| Zielgruppe | privat, Labor, Einstieg | Hoster, Unternehmen | Behörden, KRITIS |
| Kryptoprofil | `bsi-strict` (Standard) oder `compatible` | nur `bsi-strict` | nur `bsi-strict` |
| Quarantäne neuer Knoten, schrittweiser Rollout, Verschlüsselung ruhender Daten | ja | ja | ja |
| TPM 2.0 bei Installation auf Platte | empfohlen; ohne TPM wählbare Schutzart (siehe unten) | Pflicht, sonst Abbruch | Pflicht, sonst Abbruch |
| Kritische Rollen (Voter, Schlüsselverwaltung, Identität, Zellen-CA) | auch niedrige Vertrauensstufen, mit sichtbarer Warnung | mindestens T3, mit Attestierung T4 | T4 (bis dahin T3 mit Warnung) |
| Übrige Knoten | beliebig | nach Rollenregeln | mindestens T3 |
| Secure Boot mit eigenen Schlüsseln | wo die Firmware es erlaubt | wo die Firmware es erlaubt | Pflicht |
| OpenSCAP-Referenz | ANSSI-BP-028 intermediary | intermediary | intermediary und enhanced |
| DNSSEC für Plattform-Zonen | Standard aus | Standard an | Standard an |
| Herkunftsnachweis für KI-Modelle | Warnung | Pflicht | Pflicht |
| Zusätzlich | Adoptionsfenster für mehrere Geräte zulässig | Just-in-Time-Administration, Schlüsselteilung, Unbestreitbarkeit | längerer Bestätigungscode bei der Adoption, kein Discovery-Eingang über den Agenten, Zwei-Knoten-Betrieb bestätigt immer auf beiden Datenknoten |

Welche Schutzbedarfe hinter den Profilen stehen, zeigt die [Grundschutz-Modellierung](grundschutz.html); die
Vertrauensstufen T0 bis T4 erklärt das [Sicherheitsmodell](sicherheitsmodell.html).

### Kryptoprofile

`bsi-strict` ist Voreinstellung und folgt BSI TR-02102: TLS 1.3 ohne 0-RTT, hybride Post-Quanten-Schlüsseleinigung,
ECDSA-Signaturen, AES-256; das WireGuard-Underlay läuft nur mit der zusätzlichen Post-Quanten-Schicht. `compatible` lässt
für Alt-Clients und Geräte ohne AES-Beschleunigung zusätzliche Verfahren zu und ist im Compliance-Bericht als bewusste
Entscheidung sichtbar. Details stehen unter [Kryptografie](kryptografie.html).

### Homelab: Schutzarten der Zustandspartition {#homelab-schutzarten}

Die Zustandspartition eines Knotens ist normalerweise mit LUKS2 verschlüsselt und an das TPM 2.0 gebunden. Viele ältere
Homelab-Geräte haben kein nutzbares TPM 2.0. Für diesen Fall bietet das Betriebsprofil `homelab` – und **nur** dieses Profil,
**nur** ohne TPM 2.0 und nur bei einer Installation auf Platte – eine Wahl der Schutzart. Entschieden am 2026-11-23.

| Schutzart | Wirkung | Kennzeichnung |
|---|---|---|
| `tpm` | LUKS2, entsperrt über das TPM an eine signierte PCR-Richtlinie | Standard, sobald ein TPM 2.0 vorhanden ist |
| `keyfile` | LUKS2 mit einer zufälligen Schlüsseldatei auf der EFI-Partition derselben Platte; der Knoten startet ohne Eingabe, eine Passphrase dient als Rückfall | **Standard ohne TPM 2.0 im Profil `homelab`**; als „UNSICHER“ markiert |
| `passphrase` | LUKS2, Passphrase-Eingabe an der Konsole bei jedem Start, auch nach Updates | Hinweis im Plan; der Knoten wartet sichtbar auf Entsperrung |
| `none` | keine Verschlüsselung der Zustandspartition | als „UNSICHER“ markiert |

Für `keyfile` und `none` gilt: **Wer die Platte hat, hat den Zustand.** Die Plattform macht das an mehreren Stellen sichtbar.
Der Einrichtungsplan zeigt eine Warnung, und der Knoten trägt eine eigene Statusbedingung. Seine Vertrauensstufe ist auf
höchstens `basic` (T1) gedeckelt. Damit greifen die Platzierungsregeln des Sicherheitsmodells automatisch, etwa für
schutzbedürftige Workloads. Die Härtungsprüfung führt die Schutzart als ABW mit dem Vermerk „UNSICHER“, nicht als FAIL. Es
handelt sich um eine freigegebene Betriebsart, nicht um einen Fehler.

Bei `keyfile` gibt es einen Rückweg: Die Aktion „Schlüsseldatei entfernen“ (mit Probelauf und Audit-Eintrag) löscht Datei
und Schlüsselplatz, danach entsperrt der Knoten per Passphrase. Bei `none` führt der Weg zurück nur über eine
Neuinstallation. Auf Geräten **mit** TPM 2.0 wird eine unverschlüsselte Zustandspartition nie akzeptiert; der Start schlägt
dann geschlossen fehl. Zielbild für Geräte ohne TPM ist eine netzgebundene Entsperrung durch vertraute Knoten der Zelle.

## Bezug zu den Regelwerken

| Regelwerk | Beitrag der Plattform | Typische Nachweise |
|---|---|---|
| **BSI C5:2026** | technische Basiskriterien als Messlatte für Voreinstellungen und Funktionen, u. a. Mandantentrennung, Lieferkette, Post-Quanten-Kryptografie | Profil `standard-c5`, Prüfberichte, Shared-Responsibility-Matrix |
| **ISO/IEC 27001/27017** | Struktur des Anforderungskatalogs; jede Policy-Regel nennt Anhang-A-Controls | Regelbezüge im Nachweisbericht |
| **IT-Grundschutz / Grundschutz++** | Modellierung des Teil-Informationsverbunds „Plattform“; Härtung nach SYS.1.3 bzw. KONF-Anforderungen | Härtungsbericht, Grundschutz++-Zitate je Regel, OSCAL (geplant) |
| **NIS2 / BSIG** | Bausteine für Risikomanagementmaßnahmen der Betreiber: Protokollierung, Schwachstellen- und Patchmanagement, Kryptografie, Zugriffskontrolle | Audit-Log, Update-Stand je Knoten, Prüfberichte |
| **Cyber Resilience Act** | Produktpflichten: sichere Voreinstellungen, Schwachstellenbehandlung, Meldeprozess, SBOM, Update-Integrität | SBOM/VEX, signierte und reproduzierbare Releases, Sicherheitsrichtlinie |
| **DSGVO** | Privacy by Default, keine Telemetrie ohne Opt-in, Krypto-Löschung, gekennzeichnete personenbezogene Felder | Egress-Prüfung (geplant), Löschnachweise |
| **BSI TR-02102** | maßgeblich für alle Kryptoverfahren | Krypto-Regeln, Handshake-Matrix, Krypto-Inventar |
| **BSI TR-03183** | SBOM-Pflichtfelder | SBOM je Binary und Image |
| **CIS, ANSSI-BP-028** | Prüfgerüste für die Härtung des OS-Images | Härtungsbericht, OpenSCAP-Ergebnis |

Welche Regelwerke mit welcher Relevanz gelten und wie Konflikte aufgelöst werden, steht unter
[Compliance-Anforderungen](compliance-anforderungen.html). Die Entscheidungen hinter Profilen und Prüfungen sind im
[Entscheidungsprotokoll](entscheidungen.html) nachvollziehbar.
