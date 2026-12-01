title: Entscheidungsprotokoll
summary: Die wesentlichen Architektur- und Produktentscheidungen von BYOC mit Datum, gewählter Option, Begründung und verworfenen Alternativen – gruppiert nach Bereichen und verlinkt auf die ausführliche Dokumentation.
group: konzept
order: 195
quelle: Architekturentscheidungen (ADRs), Review-Festlegungen und Entscheidungsabschnitte der Konzepte
---

Dieses Protokoll sammelt die Entscheidungen, die BYOC prägen. Jeder Eintrag nennt das Datum, die gewählte Option, die
Begründung und – kurz – die verworfenen Alternativen. Die ausführliche Herleitung steht jeweils auf der verlinkten Seite.

- **Datum** ist der Tag, an dem die Entscheidung getroffen bzw. in einem Review festgelegt wurde.
- Spätere Entscheidungen können frühere präzisieren; dann sind beide aufgeführt.
- Entscheidungen gelten bis zu einer ausdrücklichen Revision. Geplante Überprüfungen sind vermerkt.
- „Später“ bezeichnet eine bereits vorgesehene, aber noch nicht umgesetzte Ausbaustufe.

## Technologie und Stack

| Datum | Entscheidung | Begründung | Verworfen |
|---|---|---|---|
| 2026-11-12 | **Rust als einzige Sprache des Kerns** mit festem Bibliotheksstack: tokio/axum, openraft, foca, rustls mit aws-lc-rs als einzigem Kryptoprovider. [Rust-Stack](rust-stack.html) | Speichersicherheit, ein Binary vom Raspberry Pi bis zum Server, überprüfbare Lieferkette | `ring` und OpenSSL als Provider; raft-rs und chitchat nur als Rückfall |
| 2026-11-12 | **Fremdkomponenten nur über Prozessgrenzen** (eigener Prozess, eigener Benutzer, Sandbox), nie gelinkt. [Rust-Stack](rust-stack.html) | Trennt Angriffsflächen und Lizenzen, hält Komponenten austauschbar | Direktes Linken etwa von Speicher-Bibliotheken |
| 2026-11-12 | **API-first:** Rust-Typen sind die Quelle der öffentlichen API (OpenAPI 3.1); jede Funktion gleichwertig über API, CLI, MCP und Portal. [API-first](api-first.html) | Eine Durchsetzungsstelle, prüfbare Parität, keine Funktion nur in der Oberfläche | Handgepflegte Spezifikation; Protobuf als öffentliche API (nur intern) |
| 2026-11-12 | **Portal als Svelte-5-SPA mit Vite**, eingebettet in das Agent-Binary; Überprüfung Ende 2027. [Portal](portal.html) | Kleine Bundles auf jedem Knoten, wenige Abhängigkeiten, Barrierefreiheit | React (Rückfall), Leptos, Yew, Dioxus, Vue, HTMX |
| 2026-11-12 | **Steuerungsebene:** Raft je Zelle für Sollzustand, Gossip nur für Mitgliedschaft; Steuerungsgruppe automatisch gewählt; Zeuge als leichter Voter. [Steuerungsebene](steuerungsebene.html) | Eine Wahrheit je Zelle, kein zweites Konsenssystem; Gossip löst nie destruktive Aktionen aus | Zentrale Datenbank, Entscheidungen allein aus Gossip |
| 2026-11-12 | **Zwei Knoten mit Zeuge:** Bestätigung erst, wenn beide Datenknoten den Eintrag haben; Betrieb mit Zeugenstimme nur als ausgerufener, auditierter Degraded-Modus; im Profil `erhoeht` immer beide. [Steuerungsebene](steuerungsebene.html) | Kein Datenverlust beim Ausfall eines Datenknotens | Zeugenstimme als Normalfall |
| 2026-11-12 | **Eigener Identitätsdienst** (OIDC/OAuth 2.1, Passkeys) mit Beziehungsspeicher und Cedar für die Autorisierung am Zielort. [Identität](identitaet.html) | Mandantenfähig, ohne zentrale Fremddatenbank, auf kleiner Hardware lauffähig | Keycloak, Zitadel, Kanidm; OpenFGA, OPA, SpiceDB |
| 2026-11-12 | **Netz:** automatisches WireGuard-Underlay, Mandanten-Overlay als Eigenlösung `cp-vnet` (VRF, VXLAN, nftables). [Netzwerk](netzwerk.html) | Kein zweiter Konsens, passt ins Speicherbudget kleiner Knoten, Standard-Linux-Werkzeuge | OVN/OVS (optional später), Cilium für VPCs |
| 2026-11-14 | **Speicher:** Block eigen (`cp-blk`, ublk und dm-crypt), Objekt zunächst Garage hinter eigenem S3-Frontend, Ceph nur als optionaler externer Treiber; Replikation 2+Zeuge unter drei Hosts, sonst 3. [Speicher](speicher.html) | Nutzt Raft, PKI und Fehlerdomänen der Plattform; ein Datenpfad vom Homelab bis zur Zelle | Ceph als Standard, DRBD/LINSTOR, Longhorn, SeaweedFS |
| 2026-11-14 | **KI-Inferenz nur mit externen Engines** (zuerst llama.cpp, vLLM für GPU-Server) hinter einer einheitlichen Engine-Schnittstelle; proprietäre GPU-/NPU-Laufzeiten nur als signierte, vom Betreiber freigeschaltete Erweiterung. [KI-Plattform](ki-plattform.html) | Austauschbarkeit, Standard-Image bleibt frei von proprietären Treibern | Eigene Inferenz-Engine; proprietäre Laufzeiten im Standard-Image |
| 2026-11-14 | **KI-Zugriff nur mit Plattform-Identitäten**, Modelle nur in sicheren Formaten (safetensors, GGUF), Herkunftsnachweis ab `standard-c5` Pflicht. [KI-Plattform](ki-plattform.html) | Ein Rechte- und Auditpfad, keine Code-Ausführung beim Laden | Eigene KI-Schlüssel; Pickle-Formate |
| 2026-11-16 | **Plattform-DNS:** eigener, rein autoritativer Server; Anbindung per Delegation und Weiterleitung an zwei feste VIPs je Region; DNSSEC je Zone. [Plattform-DNS](dns.html) | Cluster pflegt seine Namen selbst, schlanke Eigenentwicklung | Fremder DNS-Server; vollständige Fremdbibliothek (nur Wire-Format genutzt) |
| 2026-11-19 | **DNS-VIPs ohne Quorum:** Der Träger behält die VIP, solange seine Signaturen gültig sind; die neuere Lease gewinnt, Doppelbelegung wird angezeigt; Obergrenze je Region, Standard 24 h (2026-11-21). [Plattform-DNS](dns.html) | Namensauflösung bleibt bei Netztrennung erreichbar | Sofortige Abgabe nach Lease-Ablauf |

## Sicherheit und Kryptografie

| Datum | Entscheidung | Begründung | Verworfen |
|---|---|---|---|
| 2026-11-12 | **BSI TR-02102 maßgeblich**, Kryptoprofile `bsi-strict` (Standard) und `compatible`; hybride Post-Quanten-Schlüsseleinigung ab dem ersten Release. [Kryptografie](kryptografie.html) | Schutz gegen „jetzt mitschneiden, später entschlüsseln“, nachvollziehbare Normgrundlage | Rein klassische Verfahren im Standard |
| 2026-11-12 | **Eigene Post-Quanten-Schicht für WireGuard:** Zusatzschlüssel aus einem hybriden TLS-1.3-Kanal; im Profil `bsi-strict` seit 2026-11-14 Pflicht, Ziel ist ein eigenes TR-konformes IPsec-Underlay. [Netzwerk](netzwerk.html) | WireGuard allein ist nicht TR-konform; Schicht ohne Zusatzdienst | Rosenpass; IKE-Daemon als Fremdkomponente; WireGuard nur in `compatible` |
| 2026-11-12 | **Plattform-Root als k-aus-n-Anteile offline** in `bsi-strict`, nicht vernichtet, damit neue Regionen möglich bleiben. [Kryptografie](kryptografie.html) | Kein Online-Root, kein HSM-Zwang im Homelab | Vernichten des Roots; HSM als Pflicht |
| 2026-11-12 | **Eigene WebAuthn-Implementierung**, im MVP nur ES256. [Identität](identitaet.html) | Kein zweiter Kryptoprovider in der Lieferkette | Fertige WebAuthn-Bibliothek |
| 2026-11-12 | **Vertrauensstufen T0–T4** steuern Rollen und Platzierung; die Mindeststufen hängen am Betriebsprofil; Attestierung (T4) ab P2. [Sicherheitsmodell](sicherheitsmodell.html) | Eignung aus Hardwarenachweis statt Selbstauskunft | Bindung an das Kryptoprofil |
| 2026-11-12 | **Kein Login ab Werk;** Diagnose über befristete, aufgezeichnete Sitzungen, Tier-0-SSH nur mit kurzlebigen Zertifikaten nach Passkey-Anmeldung. [OS-Image](os-image.html) | Nachvollziehbarer Zugriff ohne dauerhafte Zugangsdaten | Passwort-Login; dauerhaft offener SSH-Zugang |
| 2026-11-13 | **Zentrale Krypto-Schnittstelle:** alle Primitive über ein Modul, nur dieses hängt an der Kryptobibliothek; neue Direktaufrufe sind CI-Fehler. [Kryptografie](kryptografie.html) | Krypto-Agilität und Prüfbarkeit an einer Stelle | Direkte Nutzung der Bibliothek in jedem Modul |
| 2026-11-13 | **Ein einziger Root-Hilfsdienst** mit festem Befehlssatz; der Agent läuft unprivilegiert, Signaturschlüssel liegen in eigenen Diensten. [Sicherheitsmodell](sicherheitsmodell.html) | Kleinste Root-Angriffsfläche, privater WireGuard-Schlüssel nie im Agenten | Agent mit Root-Rechten; polkit-Regeln |
| 2026-11-15 | **MCP-Clients:** Client-Metadaten nur von freigegebenen Domains abrufbar; leere Liste heißt „aus“. [API-first](api-first.html) | Interoperabilität ohne offene SSRF-Fläche | Vollständig offener Abruf |

## OS, Boot und Installation

| Datum | Entscheidung | Begründung | Verworfen |
|---|---|---|---|
| 2026-11-12 | **cpOS: image-basiertes OS aus Debian 13 mit mkosi**, `/usr` per dm-verity, A/B-Slots, signierte UKI. [OS-Image](os-image.html) | Natives Pi-Booten, Sicherheitsteam der Distribution, gepflegt wird ein Rezept statt Pakete | Fedora CoreOS, Flatcar, Talos-artiges Eigen-OS, NixOS, Ubuntu Core, Buildroot; Yocto als Rückfall |
| 2026-11-12 | **TPM-Bindung über eine signierte PCR-Richtlinie.** [OS-Image](os-image.html) | Updates entsperren ohne Neuversiegelung, fremde Kernel nicht | Bindung an feste Messwerte |
| 2026-11-13 | **Secure Boot mit eigenen Schlüsseln der Installation**, kein Shim-/MOK-Ausweg; im Profil `erhoeht` Pflicht; Netzboot-Lader je Installation gebaut und signiert. [Boot und Adoption](boot-adoption.html) | Kein projektweiter Vertrauensanker, Betreiber hält die Kette | Gemeinsamer Projekt-Anker; MOK |
| 2026-11-12 | **Adoption mit Bestätigungscode:** 6 Ziffern, im Profil `erhoeht` 8 Ziffern bzw. 4 Wörter; Auto-Adoption ab Werk aus; Knotenkennung vergibt die Plattform (2026-11-13). [Boot und Adoption](boot-adoption.html) | Schutz gegen fremde Knoten und Mittelsmänner | MAC-Abgleich allein; Kennung aus Hardware-Merkmalen |
| 2026-11-13 | **Discovery-Eingang nur über den Boot-Dienst**; Eingang über den Agenten je Region einschaltbar (Standard aus), in `erhoeht` gesperrt. [Boot und Adoption](boot-adoption.html) | Unvertraute Eingaben nur im Sandbox-Prozess | Agent als Standard-Eingang |
| 2026-11-13 | **Ersteinrichtung ohne Passkey** per Setup-Token und Bestätigungscode, danach einmaliger Einladungslink zur Passkey-Registrierung unter der endgültigen Adresse. [Boot und Adoption](boot-adoption.html) | Passkeys gelten nur für den endgültigen Namen | Passkey vor feststehender Portal-Adresse |
| 2026-11-14 | **Kernel-Oops führt zum Neustart** in allen Profilen; A/B-Bootzähler fängt Schleifen ab. [OS-Image](os-image.html) | Definierter Zustand statt Weiterlaufen nach Kernelfehler | Weiterlaufen nach Oops |
| 2026-11-15 | **Installation ohne TPM 2.0 bricht ab**, außer im Profil `homelab`. [Konformität](konformitaet.html#homelab-schutzarten) | Regulierte Profile bleiben ungeschwächt | Passphrase-Rückfall in allen Profilen |
| 2026-11-16 | **Installer überschreibt fremde Daten nur ausdrücklich** (Freigabe, benanntes Zielgerät, Warnung im Probelauf); Einrichtung nur mit DNS-Namen. [Boot und Adoption](boot-adoption.html) | Kein Datenverlust durch Fehlbedienung; Passkeys brauchen einen Namen | Stilles Überschreiben; Einrichtung nur über IP |

## Betriebsprofile

| Datum | Entscheidung | Begründung | Verworfen |
|---|---|---|---|
| 2026-11-12 | **Zwei Achsen:** Betriebsprofil (`homelab`, `standard-c5`, `erhoeht`) × Kryptoprofil; regulierte Profile nur mit `bsi-strict`. [Compliance-Anforderungen](compliance-anforderungen.html) | Strenge als Voreinstellung, ohne den Homelab-Betrieb unmöglich zu machen | Ein einziges Profil für alle Größen |
| 2026-11-12 | **Profil `erhoeht`:** alle Knoten mindestens T3, kritische Rollen T4 ab Verfügbarkeit der Attestierung. [Sicherheitsmodell](sicherheitsmodell.html) | Schutzbedarf „sehr hoch“ für Behörden und KRITIS | Gleiche Mindeststufen wie `standard-c5` |
| 2026-11-12 | **Auch `homelab` mit Quarantäne, schrittweisem Rollout und Verschlüsselung ruhender Daten.** [Grundschutz-Modellierung](grundschutz.html) | Ohne Mehraufwand möglich, daher Standard | Gelockerte Voreinstellungen im Homelab |
| 2026-11-23 | **Homelab ohne TPM 2.0: Schutzart der Zustandspartition wählbar** (`keyfile` als Standard, `passphrase`, `none`); `keyfile` und `none` als „unsicher“ gekennzeichnet, Vertrauensstufe höchstens `basic`. [Konformität](konformitaet.html#homelab-schutzarten) | Ältere Geräte starten ohne Eingabe an der Konsole, die Einschränkung bleibt sichtbar | Nur Passphrase; Homelab ohne TPM ganz ausschließen |
| 2026-11-25 | **Härtungsprüfung stuft diese Schutzarten als begründete Abweichung (ABW) mit Vermerk „UNSICHER“ ein**, nicht als FAIL. [Konformität](konformitaet.html) | Freigegebene Betriebsart, am Knoten sichtbar; Abnahmen bleiben aussagekräftig | Einstufung als FAIL |

## Lieferkette und Release

| Datum | Entscheidung | Begründung | Verworfen |
|---|---|---|---|
| 2026-11-12 | **Zwei Signaturwege:** öffentliche Transparenzsignatur für Releases und eigene Offline-Schlüssel (ECDSA P-384, TUF-Muster) für die Update-Kette der Knoten. [Release-Signatur](release-signatur.html) | Knoten prüfen offline, ohne Abhängigkeit von Internetdiensten | Nur ein Signaturweg |
| 2026-11-12 | **Abhängigkeiten:** keine LGPL-Bibliotheken gelinkt, MPL-2.0 nur für Build-Werkzeuge außerhalb der Artefakte. [Lizenz und Governance](lizenz-governance.html) | Klare Lizenzlage der ausgelieferten Binaries | Schwaches Copyleft im Laufzeitcode |
| 2026-11-13 | **OpenSCAP-Referenz ANSSI-BP-028** „intermediary“ für alle Images, zusätzlich „enhanced“ im Profil `erhoeht`. [Konformität](konformitaet.html) | Unabhängige zweite Meinung zur eigenen Härtungsprüfung | Nur eigene Prüfung |
| 2026-11-15 | **Plattform-Updates nur per Import signierter Bündel**, verteilt über mindestens zwei Halter; Einheit ist das ganze Release als A/B-Wechsel, rollend ein Knoten, Leader zuletzt, Health-Gate mit Rollback. [Rollout-Controller](rollout.html) | Air-Gap-tauglich, kein Online-Zwang, kontrollierter Rückweg | Online-Abruf; paketweise Updates |
| 2026-11-16 | **Versionsformat `MAJOR.MINOR.PATCH`**; Update-Metadaten offline transportierter Bündel gelten bis zum Ablauf des Manifests; Rückkehr nur auf den vorhandenen Slot. [Release-Bündel](release-buendel.html) | Eindeutige Vergleiche, Air-Gap-Import, Schutz vor Downgrade | Kalenderversionen; kurze Gültigkeit der Metadaten |

## Lizenz und Governance

| Datum | Entscheidung | Begründung | Verworfen |
|---|---|---|---|
| 2026-11-12 | **Kern unter AGPL-3.0-or-later**; Clients und SDKs Apache-2.0 OR MIT, Dokumentation CC BY 4.0, Beispiele MIT-0. [Lizenz und Governance](lizenz-governance.html) | Schließt die SaaS-Lücke, Clients frei einbettbar | Apache-2.0, MPL-2.0, GPL-3.0; EUPL-1.2 nur als Prüfoption |
| 2026-11-12 | **DCO statt CLA**; Organisationsstruktur ist bewusst nicht Teil der Ausarbeitung. [Lizenz und Governance](lizenz-governance.html) | Geringe Beitragshürde, keine Rechteübertragung | Contributor License Agreement |
| 2026-11-12 | **CRA-Arbeitsannahme Open-Source-Steward**; der Meldeprozess wird gebaut, als gälte die Pflicht bereits. [Schwachstellenmanagement](schwachstellenmanagement.html) | Vorbereitet auf die Meldepflichten, unabhängig von der Rolle | Abwarten der Rechtslage |
| 2026-11-19 | **Alpha-Name BYOC** (Build Your Own Cloud); Komponenten behalten das Präfix `cp`; Produktname im Portal konfigurierbar, auch clusterweit (2026-11-22). [Vision](vision.html) | Eingängiger Name, Betreiber können ihr Portal selbst benennen | Fester Name im Portal |

## CI und Prüfinfrastruktur

| Datum | Entscheidung | Begründung | Verworfen |
|---|---|---|---|
| 2026-11-12 | **Tests ohne Hardware-Virtualisierung:** Mehrknoten-Logik in Containern, Netzboot einzeln in emulierten VMs, Ende-zu-Ende auf echter Hardware. [OS-Image](os-image.html) | Läuft auf gewöhnlichen Build-Rechnern | Pflicht zu virtualisierungsfähigen Build-Servern |
| 2026-11-13 | **Ausnahmen der Paritätsprüfung nur mit nachverfolgtem Arbeitspaket**, für ändernde Operationen bis zum MVP keine. [Konformität](konformitaet.html) | Parität bleibt durchsetzbar | Pauschale Ausnahmen |
| 2026-11-13 | **Jede Leitlinie mit automatischer Prüfart braucht eine CI-Prüfung;** neu ist CI-20 (Wiederherstellungsübung). [Konformität](konformitaet.html) | Keine Leitlinie ohne Prüfung | Leitlinien nur per Review |
| 2026-11-29 | **CI auf selbst betriebener, quelloffener Infrastruktur**; jeder Lauf führt die vollständige Prüfkette aus, ohne kostenpflichtige Kontingente. [Compliance by Design](compliance-by-design.html) | Unabhängigkeit von Plattformanbietern, gleiche Prüfung lokal und in der CI | Gehostete CI-Kontingente |

Wie die Entscheidungen zu Profilen und Prüfungen technisch nachgewiesen werden, beschreibt die Seite
[Konformität](konformitaet.html); die Leitlinien, an denen sich jede neue Entscheidung messen lassen muss, stehen unter
[Compliance by Design](compliance-by-design.html).
