# Local Assistant Platform – Architecture Blueprint

**Version:** 0.6 – Architekturentwurf  
**Stand:** 13. Dezember 2026  
**Status:** Anforderungen und Architekturvorschlag; offene Entscheidungen sind ausdrücklich markiert.  
**Deployment-Ziel:** TrueNAS mit Docker-basierten Apps / Docker Compose  
**Projektgrenze:** Eigenständiges Projekt. Keine technische oder organisatorische Abhängigkeit von anderen KI-Projekten.

---

## 1. Projektziel

Es soll ein lokal betriebener, dauerhaft verfügbarer Assistent für technisch weniger versierte Benutzer entstehen. Der Assistent soll über zwei Oberflächen erreichbar sein:

- **OpenWebUI:** reguläre Oberfläche im lokalen Netzwerk, insbesondere am Desktop.
- **Matrix:** mobiler Zugang über eine Matrix-App auf iOS und Android.

Beide Oberflächen verwenden dieselbe Assistenzlogik, dieselben Benutzerrechte und dieselben Integrationen. Es darf keine getrennten, unterschiedlich leistungsfähigen Assistenten geben.

Der Assistent soll insbesondere:

1. Kalender und Termine lesen, anlegen, ändern und absagen.
2. Bei alltäglichen lokalen IT-Problemen helfen, etwa Lautstärke, Browser-Tabs, Fenstergröße, Downloads oder Dateisuche.
3. Lokale Dokumentation und persönliche, dauerhaft relevante Informationen über RAG und Memory berücksichtigen.
4. Das Web durchsuchen und konkrete Webseiten abrufen und deren Inhalte extrahieren.
5. Optional und bei erreichbarem Zielsystem den Linux-Desktop untersuchen und begrenzte Aktionen ausführen.

Persönliche Kontaktdaten wie die E-Mail-Adresse einer Person sind normale, strukturierte persönliche Fakten und können – nach Relevanz- und Datenschutzprüfung – in Mem0 gespeichert werden. Das bedeutet ausdrücklich nicht, dass der Assistent E-Mail-Konten oder E-Mail-Kommunikation verwalten muss. Passwortverwaltung, das Auslesen von Zugangsdaten und die Ausgabe oder automatische Eingabe von Passwörtern sind ausdrücklich nicht Bestandteil dieses Projekts. Benutzer verwenden dafür unabhängig vom Assistenten einen eigenen Passwortmanager.

Der Assistent soll verständlich und unterstützend agieren. Er ist kein allgemeiner Remote-Administrator und soll keine beliebigen Systembefehle ausführen.

## 2. Bestätigte Rahmenbedingungen

### 2.1 NAS und Dauerbetrieb

- NAS-CPU: Intel Core i3-12100T.
- Arbeitsspeicher: 16 GB RAM, gemeinsam mit TrueNAS und den übrigen NAS-Diensten genutzt.
- Das NAS ist der einzige Rechner, der für den Grundbetrieb des Assistenten dauerhaft eingeschaltet sein muss.
- Das NAS darf nicht so stark belastet werden, dass bestehende NAS-Aufgaben beeinträchtigt werden.
- Es wird keine zusätzliche Hochleistungsmaschine für den permanenten Betrieb vorausgesetzt.
- Der große AI-Rechner mit hohem Stromverbrauch ist keine Laufzeitabhängigkeit.

### 2.2 Inferenz und Kontext

Es werden zwei klar getrennte Betriebsprofile unterschieden:

- **Lokale Entwicklungs- und Simulationsumgebung:** GPU-Inferenz ist verpflichtend. Die vorhandene NVIDIA RTX 2070 wird für LLM- und Vision-Inferenz verwendet. Ein CPU-only-Inferenzprofil oder ein stiller CPU-Fallback ist für diese Umgebung ausdrücklich ausgeschlossen.
- **Produktionsbetrieb auf dem NAS:** Der bisherige Zielansatz sieht aufgrund der NAS-Hardware (i3-12100T, 16 GB gemeinsamer RAM, keine dedizierte Inferenz-GPU festgelegt) ein kleines CPU-basiertes Textmodell vor. Diese Produktionsannahme ist von der GPU-basierten Entwicklung zu unterscheiden und muss vor dem produktiven Rollout anhand realer NAS-Lastmessungen bestätigt werden. Falls CPU-Inferenz auf dem NAS nicht akzeptabel ist, muss vor dem Rollout eine andere GPU-Inferenzplatzierung beschlossen werden; sie darf nicht stillschweigend durch CPU-Fallback ersetzt werden.
- Die RTX 2070 auf dem Linux-Ziel-/Entwicklungssystem übernimmt GPU-beschleunigte Vision-Verarbeitung. In der lokalen Simulation kann dieselbe GPU zusätzlich die Textinferenz übernehmen.
- Das Kontextfenster darf maximal 64k Tokens betragen.
- 8k–16k Tokens sind der bevorzugte Standardbereich; größere Kontexte werden nur bei Bedarf verwendet.
- Modell, Quantisierung und Inferenz-Runtime müssen austauschbar bleiben.
- Modellgröße, VRAM-Verbrauch, RAM-Verbrauch, Parallelität und Antwortgeschwindigkeit müssen für jedes Betriebsprofil separat gemessen werden.

**Modellstatus:** Noch nicht endgültig festgelegt. Qwen3.5-4B Q4_K_M ist ein sinnvoller erster Testkandidat. Qwen3.5-9B Q4_K_M kann als Qualitätsvergleich getestet werden, darf aber nur übernommen werden, wenn RAM-Verbrauch, KV-Cache, Latenz und NAS-Gesamtlast akzeptabel bleiben. Keine Modellentscheidung gilt allein aufgrund einer Benchmark-Angabe als bestätigt.

### 2.3 Zielsystem für Desktop-Hilfe

- Das NAS greift bei Bedarf remote auf ein separates Linux-Zielsystem zu.
- Das Zielsystem ist keine Voraussetzung für Chat, Websuche, Kalender oder Memory.
- Ist das Zielsystem ausgeschaltet oder nicht erreichbar, bleiben alle NAS-Funktionen verfügbar. Lediglich Desktop-Diagnose und Desktop-Steuerung sind dann nicht verfügbar.
- Für visuelle Verarbeitung auf dem Zielsystem ist die dort vorhandene NVIDIA RTX 2070 vorgesehen. Die genaue Vision-Runtime und die Aufteilung zwischen lokalem Agenten und NAS sind noch festzulegen.
- Der Zielsystem-Agent soll primär Linux-Schnittstellen nutzen und Screenshots/Vision nur dann verwenden, wenn semantische oder systemnahe Informationen nicht ausreichen.

### 2.4 Netzwerkzugriff und Fernverbindung

- OPNsense ist der zentrale Router/Firewall und stellt den Tailscale-Zugang zum Heimnetz bereit.
- Tailscale wird auf OPNsense betrieben, nicht auf TrueNAS und nicht als Container des Assistant- oder Shared-Services-Stacks.
- Mobile Geräte erreichen den Matrix Homeserver von außerhalb über das Tailnet und eine von OPNsense bereitgestellte Subnetzroute.
- Die Route und die Firewall-/Tailnet-Regeln sollen auf die benötigten Ziele und Ports begrenzt werden. Ein pauschaler Zugriff auf das gesamte Heimnetz ist nicht vorausgesetzt.
- Im Heimnetz muss Matrix auch ohne Tailscale erreichbar bleiben.
- MagicDNS kann die Namen der Tailnet-Geräte auflösen. Es ersetzt nicht automatisch die interne Namensauflösung beliebiger LAN-Dienste; die konkrete Matrix-Adresse wird über interne DNS-Auflösung oder eine festgelegte interne Adresse bereitgestellt.
- Die konkrete HTTPS-Terminierung für den Matrix-Endpunkt (z. B. Reverse Proxy auf NAS oder OPNsense) ist noch festzulegen. Tailscale Serve wird nicht als Voraussetzung eingeplant.
- Bei Ausfall von Tailscale oder OPNsense bleibt der lokale Zugriff im LAN bestehen; der mobile Fernzugriff ist dann nicht verfügbar.

## 3. Architekturprinzipien

1. **NAS-first:** Der Assistent muss ohne den Desktop-Rechner vollständig für seine nicht-desktopbezogenen Funktionen nutzbar sein.
2. **Local-first:** Konversationen, Memory, RAG, interne Konfigurationsgeheimnisse und Betriebsdaten bleiben im eigenen System. Externe Datenflüsse – insbesondere Websuche und Mobile-Push – sind explizit zu dokumentieren.
3. **Zwei Oberflächen, eine Assistenzlogik:** OpenWebUI und Matrix sind Eingabe-/Ausgabekanäle. Sie implementieren keine eigene Geschäftslogik.
4. **Shared Services:** Allgemeine Infrastruktur wie Matrix-Anbindung, Websuche und Fetcher kann von mehreren unabhängigen Projekten verwendet werden.
5. **Keine unnötige VM:** Standarddeployment sind getrennte Container/Apps. Eine VM ist nur bei einer später konkret nachgewiesenen Isolations- oder Kompatibilitätsanforderung zu erwägen.
6. **Kleine, getrennte Dienste:** Keine monolithische All-in-one-Containerlösung. Dienste werden nach Verantwortung, Datenhaltung und Lifecycle getrennt.
7. **Least Privilege:** Kein Dauerbetrieb als root, kein unbeschränkter Shell-Zugriff und kein unkontrollierter Docker-Socket-Zugriff.
8. **Explizite Bestätigung:** Externe oder irreversible Aktionen benötigen geeignete Bestätigung.
9. **Modellunabhängigkeit:** Tool-Schnittstellen, Berechtigungen und Speicherlogik dürfen nicht an ein bestimmtes LLM gebunden sein.
10. **Idempotente Installation:** Wiederholte Installationsläufe dürfen keine Duplikate oder Datenverluste erzeugen.
11. **Keine automatische Wissensvermischung:** Gefetchte Webseiten werden nicht automatisch zu dauerhaftem RAG-Wissen oder persönlichem Memory.
12. **Nachvollziehbarkeit:** Aktionen und Berechtigungsentscheidungen werden protokolliert, aber keine Geheimnisse oder unnötigen privaten Nachrichteninhalte.

## 4. Logische Gesamtarchitektur

```text
                         Benutzer
                 ┌──────────┴──────────┐
                 │                     │
              OpenWebUI             Matrix-App
             (lokales LAN)        (iOS / Android)
                 │                     │
                 │             mobiles Gerät im Tailnet
                 │                     │
                 │                 Tailscale
                 │                     │
                 │              OPNsense Gateway
                 │             (Subnetzroute ins LAN)
                 │                     │
                 │                Matrix Homeserver
                 │                     │
                 │               Shared Matrix Gateway
                 │                     │
                 └──────────┬──────────┘
                            │
                            ▼
                  Assistant Backend / API
                Identität · Konversation · Rechte
                    Tool-Routing · Bestätigung
                            │
              ┌─────────────┼─────────────────┐
              │             │                 │
              ▼             ▼                 ▼
       LLM Runtime    Memory / RAG       Tool Adapter
       gemäß Profil  Mem0 + Wissen      und Integrationen
                                             │
                   ┌─────────────────────────┼────────────────────────────┐
                   │             │           │            │               │
                   ▼             ▼           ▼            ▼               ▼
                Kalender                 Websuche   Web Fetcher    Desktop Agent
                                          (SearXNG)  (Trafilatura)

                            │
                            ▼
                    Remote Desktop Agent
                     auf Linux-Zielsystem
                            │
              AT-SPI · PipeWire · Browser-API
                XDG Portals · Dateisuche
                            │
                       RTX 2070
                optionale visuelle Analyse
```

Das Diagramm zeigt logische Komponenten, keine endgültige Container- oder Prozesszuordnung.

## 5. Deployment auf TrueNAS

### 5.1 Deployment-Form

- Bevorzugt werden TrueNAS Apps / Custom Apps auf Basis von Docker Compose.
- Die Compose-Konfigurationen werden versioniert und außerhalb der TrueNAS-Weboberfläche gepflegt.
- Persistente Daten liegen in dedizierten TrueNAS-Datasets und werden in Container eingebunden.
- Container-Dateisysteme sind nicht der Speicherort für dauerhafte Daten.
- Eine VM ist für den initialen Aufbau nicht vorgesehen.

TrueNAS 27 dokumentiert Custom Apps mit Docker-Compose-YAML und unterstützt dabei eine `services:`- oder `include:`-Struktur. Die konkrete Möglichkeit, Deployments vollständig automatisiert über eine unterstützte TrueNAS-Schnittstelle anzulegen, muss vor Implementierung geprüft werden.

### 5.2 Getrennte Deployment-Gruppen

Die Installation wird in mindestens zwei voneinander unabhängige Deployment-Gruppen getrennt.

#### A. Assistant Stack – projektspezifisch

| Komponente | Verantwortung |
|---|---|
| OpenWebUI | Lokale Benutzeroberfläche und Chat-Verlauf der UI |
| Assistant Backend | Zentrale Konversation, Identität, Rechte, Tool-Auswahl und Bestätigungsabläufe |
| LLM Runtime | OpenAI-kompatible Inferenz-API; lokale Entwicklung zwingend GPU-beschleunigt (RTX 2070), NAS-Produktionsprofil gemäß Abschnitt 2.2 |
| Mem0 | Langzeit-Memory für freigegebene persönliche/relevante Fakten |
| Datenhaltung | Konversation-/Aufgabenstatus, Metadaten und Vektorsuche gemäß finaler Auswahl |
| RAG-Ingestion | Dokumente einlesen, zerlegen, indexieren und aktualisieren |

Die konkrete Datenbankkombination ist noch offen. Es soll nicht vorsorglich eine Vielzahl redundanter Datenbanken betrieben werden. Eine einzelne Datenhaltung mit passender Vektorerweiterung ist zu prüfen, sofern sie die gewählten Mem0- und RAG-Anforderungen zuverlässig erfüllt.

#### B. Shared Services Stack – projektübergreifend

| Komponente | Verantwortung | Status |
|---|---|---|
| Matrix Homeserver | Matrix-Accounts, Räume und Ereignisse | Synapse als bevorzugter Kandidat; noch zu bestätigen |
| Shared Matrix Gateway / Bridge | Nachrichten zwischen Matrix und registrierten Projekten routen | Als eigenständiger, wiederverwendbarer Dienst vorgesehen |
| SearXNG | Metasuchmaschine mit strukturierter Ergebnis-API | Vorgesehen |
| Valkey | Interner Datendienst für die gewählte SearXNG-Konfiguration | Mit SearXNG bereitstellen, soweit von der eingesetzten Version benötigt |
| Web Fetcher | URLs laden, Inhalt extrahieren und normalisieren | Eigener kleiner API-Dienst, vorgesehen |

**Begriffsklärung Matrix:** Der Matrix Homeserver (z. B. Synapse) ist nicht dasselbe wie die projektspezifische Bot-/Gateway-Komponente. Der Shared Matrix Gateway ist hier kein zwingender Protokoll-Übersetzer zu WhatsApp oder Telegram, sondern die wiederverwendbare Verbindung zwischen Matrix-Nachrichten und internen Projekten. Die konkrete Implementierung (z. B. Python-basierter Matrix-Client/Bot) bleibt offen.

#### C. Host-/Zielsystem-Komponenten

| Komponente | Ausführungsort | Verantwortung |
|---|---|---|
| Desktop Agent | Nativ auf dem Linux-Zielsystem, im Benutzerkontext | Informationen und freigegebene Aktionen in der aktiven Desktop-Sitzung |
| Vision Runtime | Optional auf dem Zielsystem mit RTX 2070 | Screenshot-/GUI-Analyse bei Bedarf |

Der Desktop Agent gehört nicht in einen NAS-Container. Er benötigt Zugriff auf die laufende grafische Sitzung und deren DBus-, Accessibility-, Audio- und Portal-Schnittstellen.

#### D. Extern verwaltete Netzwerk-Infrastruktur

| Komponente | Ausführungsort | Verantwortung | Lifecycle-Eigentümer |
|---|---|---|---|
| Tailscale | OPNsense | Tailnet-Anbindung und Subnetzroute für den mobilen Zugriff auf ausgewählte LAN-Dienste | OPNsense-/Netzwerkbetrieb, nicht Assistant-Projekt |

Tailscale ist eine externe Infrastruktur-Abhängigkeit. Es wird nicht durch den NAS-Installer installiert, aktualisiert oder entfernt und gehört in keine Compose-Datei dieses Projekts. Das Projekt prüft lediglich, ob der konfigurierte Matrix-Endpunkt vom vorgesehenen Zugriffspfad erreichbar ist.

### 5.3 Lokale Entwicklungs- und Simulationsumgebung

Die vollständige Anwendung muss zunächst auf einem lokalen Linux-Rechner entwickelt und integriert getestet werden können. Diese Umgebung verwendet dieselben Projekt- und Service-Komponenten wie das spätere NAS-Deployment, aber eigene Konfigurationen, Daten, Secrets und Netzwerk-Endpunkte.

**GPU-Inferenz ist für die lokale Entwicklungs- und Simulationsumgebung verpflichtend.**

- Die NVIDIA RTX 2070 des lokalen Linux-Rechners wird für LLM-Inferenz und Vision-Inferenz verwendet.
- CPU-only-Inferenz ist in diesem Profil nicht zulässig. Es darf keinen automatischen oder stillen Rückfall auf CPU-Inferenz geben.
- Der LLM-Server muss mit NVIDIA-CUDA-Unterstützung gebaut oder als passendes CUDA-Container-Image betrieben werden.
- Docker muss über NVIDIA Container Toolkit bzw. die dafür vorgesehene NVIDIA-Container-Runtime Zugriff auf die GPU erhalten.
- Die GPU-Zuweisung wird explizit in der Compose-Konfiguration festgelegt. Container ohne GPU-Aufgabe erhalten keinen GPU-Zugriff.
- Start- und Healthchecks müssen verifizieren, dass die erwartete GPU innerhalb des Inferenzcontainers sichtbar ist und tatsächlich für die Inferenz genutzt wird. Ist die GPU nicht verfügbar, schlägt der GPU-Inferenzdienst mit einer klaren Fehlermeldung fehl.
- Die lokale Simulation verwendet dieselbe OpenAI-kompatible Inferenzschnittstelle wie das Assistant Backend erwartet. Dadurch bleibt die Anwendungslogik unabhängig von der konkreten Runtime.
- Die lokale Entwicklungsumgebung darf CPU für Backend, Datenbank, Websuche, Fetcher und sonstige reguläre Dienste verwenden. Das Verbot von CPU-only bezieht sich auf Modellinferenz, nicht auf normale Serverprozesse.
- Desktop Agent und Sitzungsintegration laufen nativ im Benutzerkontext des Linux-Desktops. Sie werden nicht in einen isolierten Container verschoben, wenn dadurch Wayland/X11-, DBus-, PipeWire- oder Accessibility-Zugriff unzuverlässig würde.
- Text- und Vision-Inferenz teilen sich die RTX 2070. VRAM-Belegung und gleichzeitige Modelllast müssen gemessen werden. Standardmäßig ist eine kontrollierte Ausführung bzw. ein Ressourcenmanager vorzusehen, damit LLM und Vision-Modell nicht unkontrolliert um VRAM konkurrieren.
- Die lokale GPU-Simulation prüft das Verhalten und die Integration der Anwendung. Sie ist kein Ersatz für die spätere Messung des Ressourcenverbrauchs auf dem NAS.

Für Docker Compose ist die GPU-Zuweisung über Device Reservations (`deploy.resources.reservations.devices`) mit NVIDIA-Treiber und `capabilities: [gpu]` vorgesehen. Die endgültige Konfiguration muss mit der auf dem Entwicklungsrechner installierten Docker-/Compose-Version getestet werden.

### 5.4 Grobe Dataset-Struktur

Die endgültigen Pfade werden an die bestehende TrueNAS-Struktur angepasst. Als logische Struktur ist vorgesehen:

```text
<pool>/apps/assistant/
├── openwebui/
├── assistant-backend/
├── llm-models/
├── mem0/
├── database/
├── rag-data/
├── config/
├── secrets/
├── logs/
└── backups/

<pool>/apps/shared-platform/
├── matrix-homeserver/
├── matrix-gateway/
├── searxng/
├── valkey/
├── web-fetcher/
├── config/
├── secrets/
└── backups/
```

Secrets dürfen nicht in ein öffentliches Git-Repository oder ungeschützte Compose-Dateien eingecheckt werden.

## 6. Installations- und Abhängigkeitsmanager

### 6.1 Ziel

Die Installation soll benötigte Dienste erkennen, kompatible vorhandene Dienste wiederverwenden und fehlende Dienste kontrolliert bereitstellen. Dadurch soll das Projekt sowohl auf einem frischen NAS als auch in einer Umgebung mit bereits vorhandenen Shared Services installierbar sein.

### 6.2 Dependency Manifest

Alle Abhängigkeiten werden deklarativ beschrieben. Ein Eintrag soll mindestens enthalten:

- stabiler Dienstname und Zweck
- erforderlich oder optional
- intern zu installieren oder extern verwaltet
- erwartete API-/Protokollversion bzw. Kompatibilitätsbereich
- Healthcheck und Funktionstest
- Endpoint/Service Discovery
- bevorzugtes Deployment-Manifest / Compose-Datei
- Daten- und Konfigurationspfade
- Lifecycle-Eigentümer (Assistant oder Shared Platform)
- Update- und Backup-Verantwortung

### 6.3 Zustände und Verhalten

| Zustand | Verhalten |
|---|---|
| Compatible / Reuse | Vorhandenen Dienst nach API- und Funktionstest wiederverwenden |
| Missing / Provision | Fehlenden Dienst gemäß Manifest bereitstellen |
| Incompatible | Nicht überschreiben; Konflikt erklären und manuelle Entscheidung verlangen |
| Unreachable | Ursache prüfen; nicht automatisch als „nicht installiert“ behandeln |
| Unmanaged / External | Endpoint verwenden, aber Deployment und Lifecycle nicht verändern |

Die Prüfung darf sich nicht nur auf Containernamen oder offene Ports stützen. Entscheidend sind Healthcheck, API-Version und ein ungefährlicher Funktionstest.

Externe Infrastruktur wie OPNsense/Tailscale wird nicht provisioniert. Der Installer darf lediglich die Erreichbarkeit des konfigurierten Endpoints und – soweit technisch möglich – die benötigte Netzwerkverbindung prüfen. Fehlende Routen, ACLs oder Firewallregeln werden als externe Installationsvoraussetzung gemeldet und nicht automatisch verändert.

### 6.4 Installationsablauf

1. NAS-/TrueNAS-Version, Speicherplatz und verfügbare Ressourcen prüfen.
2. Vorhandene Apps und Abhängigkeiten erfassen.
3. Konfiguration und Deployment-Modus laden.
4. Vorhandene Dienste auf Erreichbarkeit und Kompatibilität prüfen.
5. Fehlende erforderliche Shared Services bereitstellen.
6. Shared Services validieren.
7. Assistant Stack bereitstellen.
8. Verbindungen, Berechtigungen und grundlegende Funktionspfade testen.
9. Installationsmanifest mit tatsächlichen Endpoints, Versionen und Lifecycle-Eigentümern speichern.
10. Ergebnis und manuelle Restschritte ausgeben.

### 6.5 Sicherheits- und Lifecycle-Regeln

- Installation muss idempotent sein.
- Bestehende Daten und Zugangsdaten von bereits eingerichteten Diensten dürfen nicht überschrieben werden.
- Bestehende Shared Services dürfen nicht stillschweigend aktualisiert oder ersetzt werden.
- Entfernen des Assistant Stack darf keine Shared Services löschen.
- Entfernen oder Aktualisieren von Shared Services benötigt einen eigenen, bewussten Vorgang.
- Der Installer darf nicht als dauerhaft privilegierter Container mit unbeschränktem Zugriff auf `/var/run/docker.sock` laufen.
- Bevorzugt wird ein einmalig ausgeführtes Admin-/Bootstrap-Werkzeug. Die konkrete Automatisierung über TrueNAS ist noch zu validieren. Solange keine geeignete, unterstützte API nachgewiesen ist, muss der Installer die Compose-Konfiguration vorbereiten und den kontrollierten Import in TrueNAS Apps unterstützen.

## 7. Kommunikation und APIs

### 7.1 Gemeinsames Assistant Backend

Das Assistant Backend ist der zentrale Einstiegspunkt für alle Konversationskanäle.

Es soll bereitstellen:

- eine OpenAI-kompatible Chat-API für OpenWebUI
- eine dokumentierte interne API für den Shared Matrix Gateway
- zentrale Zuordnung von Benutzer, Kanal, Konversation und Berechtigungen
- Tool-Routing, Validierung und Bestätigungsabläufe
- einheitliche Fehlerbehandlung und Audit-Ereignisse

OpenWebUI und Matrix dürfen nicht zwei voneinander unabhängige Tool- und Berechtigungslogiken implementieren.

### 7.2 OpenWebUI

- OpenWebUI wird im LAN bereitgestellt.
- Es verbindet sich mit dem Assistant Backend, nicht mit einer zweiten, unabhängig konfigurierten Assistenzlogik.
- Der Assistant Backend ruft die LLM Runtime und freigegebene Tools auf.
- Externe APIs können über OpenAPI-Schnittstellen angebunden werden.
- Admins können Tool-Verfügbarkeit pro Benutzer/Rolle begrenzen.

OpenWebUI unterstützt externe OpenAPI-Toolserver. Die endgültige Nutzung dieser Funktion muss so erfolgen, dass Berechtigungen und Tool-Entscheidungen weiterhin zentral kontrolliert werden.

### 7.3 Matrix Gateway

- Der Gateway empfängt Ereignisse aus einem oder mehreren festgelegten Matrix-Räumen/DMs.
- Er validiert Matrix-Benutzer, Bot-Identität, Raum und Projektzuordnung.
- Er leitet Nutzernachrichten an das Assistant Backend weiter.
- Er sendet Antworten zurück in den jeweiligen Raum.
- Er verwaltet keine persönliche Memory- oder Tool-Geschäftslogik.
- Mehrere unabhängige Projekte müssen über getrennte Registrierungen, Bot-Identitäten oder explizite Routing-Regeln angebunden werden können.
- Das Gateway muss Nachrichten-Duplikate, Wiederholungen und fehlgeschlagene Zustellungen robust behandeln.

E2EE-Unterstützung für Bot-Räume muss bei der Auswahl der Matrix-Bibliothek ausdrücklich getestet werden. Verschlüsselte Räume sind nicht automatisch für jeden Bot-Client lesbar. Schlüsselmaterial und Crypto-Store müssen persistent und geschützt verwaltet werden.

## 8. Matrix, mobile Apps und Fernzugriff

### 8.1 Vorgesehene Komponenten

- **Homeserver:** Synapse ist der bevorzugte, aber noch nicht endgültig bestätigte Kandidat.
- **iOS und Android:** Element X ist der bevorzugte Client-Kandidat.
- **Alternative:** FluffyChat kann als alternativer Client getestet werden.
- **Shared Gateway:** unabhängiger Matrix-Nachrichten-/Bot-Gateway für mehrere Projekte.

Element X und FluffyChat sind im Matrix-Ökosystem für iOS und Android gelistet. Die endgültige Client-/Homeserver-Kombination muss mit Login, E2EE, Benachrichtigungen und der geplanten Gateway-Anbindung getestet werden.

### 8.2 Tailscale über OPNsense

- Tailscale läuft auf OPNsense. OPNsense stellt die Verbindung zwischen mobilen Tailnet-Geräten und den ausgewählten Diensten im Heimnetz her.
- OPNsense wird dafür als Tailscale-Subnet-Router konfiguriert. Die erforderliche LAN-Route wird im Tailnet freigegeben und durch passende Tailnet-ACLs sowie OPNsense-Firewallregeln eingeschränkt.
- Der Zugriff soll zunächst auf den Matrix Homeserver und dessen benötigten HTTPS-Port begrenzt werden. Ein pauschaler Zugriff auf das gesamte LAN ist nicht das Ziel.
- Die Tailscale-Installation und -Aktualisierung auf OPNsense gehört zur Netzwerk-Infrastruktur und nicht zum Assistant-NAS-Installer.
- Die OPNsense-Tailscale-Integration ist laut Tailscale-Dokumentation ein community-supported OPNsense-Plugin. Unterstützte OPNsense-Version, Plugin-Verfügbarkeit, Updateweg und Verhalten nach Firmware-Updates müssen auf dem konkreten OPNsense-System validiert werden.
- MagicDNS stellt Namen für Geräte im Tailnet bereit. Für den Matrix-Dienst im LAN muss zusätzlich geklärt werden, ob die App eine interne DNS-Adresse über den vorhandenen DNS-Dienst auflöst oder eine stabile interne Adresse verwendet. MagicDNS allein erzeugt nicht automatisch einen DNS-Namen für jeden Dienst hinter dem Subnet-Router.
- Tailscale Serve wird nicht vorausgesetzt: Tailscale läuft auf OPNsense, während der Matrix Homeserver auf dem NAS liegt. Für HTTPS zum NAS-Dienst ist ein geeigneter Reverse Proxy bzw. eine TLS-Konfiguration am Matrix-Endpunkt vorzusehen.
- Keine öffentliche Portweiterleitung und kein Tailscale Funnel als Standard.
- Innerhalb des Heimnetzes bleibt der Matrix Homeserver unabhängig von Tailscale erreichbar.

Der Fernzugriff hängt von OPNsense, dessen Tailscale-Verbindung, der freigegebenen Subnetzroute und den Firewall-/Tailnet-Regeln ab. Bei Ausfall dieses Pfads funktioniert der lokale Matrix-Zugriff im LAN weiterhin.

### 8.3 Push-Benachrichtigungen

Tailscale allein weckt keine schlafende Messenger-App. Zuverlässige Hintergrundbenachrichtigungen benötigen die Push-Infrastruktur der mobilen Plattform.

Vorgesehener Ausgangspunkt:

- Element X mit dessen unterstütztem Push-Weg über APNs bzw. FCM und den Element Push Gateway.
- Android kann alternativ mit einem UnifiedPush-kompatiblen Client und einem selbst betriebenen Push-Distributor wie ntfy untersucht werden.
- Für iOS ist die Verfügbarkeit einer vollständig selbst gehosteten Push-Lösung nicht vorauszusetzen.

**Datenschutzgrenze:** Der Matrix Homeserver kann für Push-Benachrichtigungen Ereignis-Metadaten an ein externes Push Gateway übermitteln. Die genaue Payload und der konkrete Datenfluss müssen anhand der ausgewählten Client-/Gateway-Kombination dokumentiert werden. Push ist damit eine bewusste externe Abhängigkeit und darf nicht als vollständig LAN-intern dargestellt werden.

### 8.4 Federation

- Initial ist keine Kommunikation mit fremden Matrix-Homeservern erforderlich.
- Federation soll initial deaktiviert bleiben, sofern keine konkrete Anforderung für externe Matrix-Kommunikation besteht.
- Eine spätere Aktivierung wäre eine bewusste Architektur- und Sicherheitsänderung und ist nicht Bestandteil des ersten Releases.

## 9. Websuche und Web Fetcher

### 9.1 SearXNG

SearXNG ist der vorgesehene selbst gehostete Metasuchdienst.

Aufgaben:

- allgemeine Websuche
- Nachrichtensuche und zeitliche Filter, soweit von den konfigurierten Engines unterstützt
- strukturierte Suchergebnisse für das Assistant Backend
- Rückgabe von Titel, URL, Snippet und verfügbaren Metadaten

Die JSON-API muss in der SearXNG-Konfiguration aktiviert und intern erreichbar sein.

**Abhängigkeit:** Die aktuelle SearXNG-Dokumentation beschreibt die Umstellung von Redis auf Valkey. Die tatsächliche Valkey-Anforderung wird anhand der verwendeten SearXNG-Version und Funktionen festgelegt. Valkey soll nicht vorsorglich als allgemeiner Cache für alle Dienste eingesetzt werden.

**Datenschutz:** SearXNG ist selbst gehostet, aber Suchanfragen werden an ausgewählte externe Suchmaschinen/Engines weitergeleitet. Keine ungefilterten Chatverläufe, Passwörter, personenbezogenen Kontaktdaten oder sonstigen vertraulichen Inhalte als Suchanfrage senden. Query-Minimierung und Engine-Auswahl sind Teil der Konfiguration.

### 9.2 Web Fetcher

Der Fetcher ist ein eigenständiger interner Dienst, vorzugsweise als schlanke FastAPI-Anwendung.

Initiale Technologie:

- HTTP-Client für den Abruf öffentlicher Webseiten
- Trafilatura für Artikel-/Haupttext-Extraktion und Metadaten
- JSON als normalisiertes Ausgabeformat

Vorgesehene logische Funktionen:

- `web.search(query, options)` – SearXNG abfragen
- `web.fetch(url, options)` – eine angegebene URL abrufen und extrahieren

Ein Fetch-Ergebnis soll mindestens enthalten:

- angeforderte URL und finale URL nach Weiterleitungen
- HTTP-Status und Content-Type
- Titel, Autor und Veröffentlichungsdatum, sofern vorhanden
- Abrufzeitpunkt
- extrahierter Haupttext bzw. Markdown
- Extraktionsstatus und Fehlerhinweise

### 9.3 Fetcher-Sicherheit

Der Fetcher muss als potenzieller SSRF-Einstieg behandelt werden. Mindestanforderungen:

- nur erlaubte HTTP-/HTTPS-Schemata
- private, Loopback-, Link-Local- und sonstige interne/geschützte IP-Bereiche blockieren
- DNS-Auflösung und Ziel-IP vor Abruf prüfen
- Weiterleitungen begrenzen und jede Weiterleitung erneut validieren
- Schutz gegen DNS-Rebinding
- Zeitlimits und maximale Antwortgrößen
- nur benötigte Content-Types akzeptieren
- keine lokalen Dateien, Unix-Sockets oder Cloud-Metadaten-Endpunkte abrufen
- Rate-Limits und Abrufprotokoll ohne unnötige Seiteninhalte

JavaScript-gerenderte Seiten und Browserautomation sind kein Muss für Version 1. Ein isolierter Playwright-Fallback kann später ergänzt werden.

### 9.4 Untrusted Content und RAG

Webseiten sind nicht vertrauenswürdige externe Eingaben. Inhalte dürfen keine Systemanweisungen, Berechtigungen oder Tool-Policies überschreiben.

Ein Fetch erzeugt zunächst nur temporären Recherchekontext. Die automatische Aufnahme jeder abgerufenen Seite in RAG oder Memory ist ausdrücklich ausgeschlossen. Eine dauerhafte Wissensaufnahme braucht einen separaten, nachvollziehbaren Ingestion-Schritt.

## 10. Memory und RAG

Die beiden Konzepte haben unterschiedliche Verantwortungen. Mem0 enthält ausdrücklich auch relevante persönliche Stammdaten und Zuordnungen, nicht nur Gesprächsvorlieben. Dazu kann beispielsweise gehören, dass eine bestimmte Person eine bestimmte E-Mail-Adresse verwendet. Die Speicherung dieser Kontaktdaten ist unabhängig von einer E-Mail-Integration: Der Assistent bietet in dieser Projektversion keine E-Mail-Suche, keinen E-Mail-Versand und keine Verwaltung von Postfächern an.

| Komponente | Aufgabe | Beispiel |
|---|---|---|
| Mem0 | Langfristig relevante, personenbezogene Erinnerungen und Stammdaten | bevorzugte Sprache, bekannte Geräte, Vorlieben, Name und E-Mail-Adresse einer Person |
| RAG | Dokumentiertes Wissen aus bereitgestellten Quellen | lokale IT-Anleitungen, Gerätehandbücher, Haus-/Netzwerkdokumentation |
| Konversationsspeicher | laufender Gesprächs-/Aufgabenstatus | aktueller Dialog, ausstehende Bestätigung |

Regeln:

- Nicht jede Nachricht wird automatisch als Memory gespeichert.
- Memory-Writes laufen durch einen zentralen Relevanz-, Duplikat- und Datenschutzprozess.
- Passwörter, API-Schlüssel, Tokens, private Schlüssel und Recovery-Codes gehören niemals in Mem0, RAG oder normale Gesprächslogs. Eine versehentlich im Gespräch mitgeteilte geheime Zeichenfolge darf nicht als Memory übernommen werden.
- RAG-Dokumente erhalten Quelle, Erstellungs-/Abrufdatum und Versionsinformationen.
- Benutzerbezogene Memory-Daten müssen strikt nach Benutzer getrennt sein.
- Der Datenbank- und Vector-Store-Backend wird nach Prüfung der Mem0-Kompatibilität und des RAM-Budgets festgelegt.

## 11. Kalenderintegration

Kalenderfunktionen werden über austauschbare Adapter integriert. E-Mail-Konten und E-Mail-Kommunikation sind ausdrücklich nicht Bestandteil des Projektumfangs dieser Version. Eine in Mem0 gespeicherte E-Mail-Adresse ist lediglich ein persönliches Kontaktdatum und begründet keine E-Mail-Integration.

Mögliche Kalender-Schnittstellen je nach vorhandener Umgebung:

- CalDAV
- Anbieter-API, sofern lokal oder datenschutzkonform verfügbar

Funktionsbereiche:

- Termine und Kalenderübersichten lesen
- Freie Zeiträume ermitteln
- Termine erstellen, verschieben und absagen
- Änderungen vor der Ausführung zusammenfassen und bestätigen lassen
- Kalenderzugriffe pro Benutzer und Kalender begrenzen

Der Kalenderadapter soll keine Anbieterlogik in das allgemeine Assistant Backend einbauen.

## 12. Linux Desktop Agent

### 12.1 Verantwortung und Ausführungsort

Der Desktop Agent läuft nativ auf dem Linux-Zielsystem und möglichst als User-Service im Kontext der angemeldeten grafischen Sitzung. Er wird nicht als NAS-Container betrieben.

Der Agent ist nur aktiv, wenn das Zielsystem läuft und erreichbar ist. Seine Nichtverfügbarkeit darf den übrigen Assistenten nicht blockieren.

### 12.2 Funktionsumfang

Priorität haben sichere, systemnahe und semantische Schnittstellen:

| Anwendungsfall | Bevorzugte Quelle / Schnittstelle |
|---|---|
| Offene Fenster und Anwendungen | Window-Manager / Desktop-API |
| Browser-Tabs und Browserzustand | Browser-API bzw. Browser-Erweiterung, falls erforderlich |
| Lautstärke von YouTube oder anderen Anwendungen | PipeWire / WirePlumber |
| Verfügbare Audio-Geräte | PipeWire / WirePlumber |
| Fenster maximieren/vergrößern | Window-Manager / Desktop-API |
| UI-Elemente erkennen | AT-SPI / Accessibility |
| Bildschirmaufnahme | XDG Desktop Portal ScreenCast bzw. desktop-spezifische Schnittstelle |
| Maus-/Tastatursteuerung | XDG Desktop Portal RemoteDesktop oder kontrollierte Desktop-API |
| Downloads und Dateisuche | freigegebene Dateisystembereiche und Suchindex |

Screenshots und Vision-Modelle sind Fallback bzw. Ergänzung, wenn strukturierte Schnittstellen nicht genug Informationen liefern.

### 12.3 Visuelle Analyse

- Die RTX 2070 auf dem Zielsystem ist für die optionale GPU-beschleunigte visuelle Analyse vorgesehen.
- Das Haupt-LLM bleibt auf dem NAS.
- Die konkrete Vision-Modellfamilie, Runtime und Frage, ob Bilddaten lokal auf dem Zielsystem analysiert oder an einen NAS-Dienst übergeben werden, sind noch offen.
- Bildanalyse darf nicht bei jedem Routineproblem erzwungen werden.
- Screenshots sollen nach Möglichkeit zugeschnitten, verkleinert und nur bei Bedarf übertragen werden.

### 12.4 Steuerungs- und Sicherheitsgrenzen

- Kein unbeschränkter Shell- oder Root-Zugriff.
- Kein generisches `exec`-Tool für das LLM.
- Nur explizit definierte und validierte Operationen.
- Änderungen an Systemkonfiguration, Löschen, Installieren, Senden oder sonstige folgenreiche Aktionen benötigen Bestätigung.
- Ein sofortiger Abbruch der Steuerung muss möglich sein.
- Der Agent muss Aktionen und Ergebnisse melden, nicht deren Erfolg vorab behaupten.
- Remote-Transport (HTTPS-API über Tailnet, SSH-basierte Verwaltung oder Kombination) bleibt offen. SSH ist zunächst für Administration geeignet, nicht automatisch für Desktop-Automation.

## 13. Berechtigungen, Identität und Sicherheit

- Benutzeridentität ist kanalübergreifend konsistent zuzuordnen.
- Matrix-IDs und OpenWebUI-Benutzer dürfen nicht nur anhand des Anzeigenamens verknüpft werden.
- Jede Tool-Ausführung prüft Benutzer, Projekt, Aktion und Zielressource.
- Das LLM ist kein Autorisierungsmechanismus. Es darf nicht selbst festlegen, ob ein Benutzer eine geschützte Aktion ausführen oder eine Ressource verändern darf.
- Schreibende oder sicherheitsrelevante Aktionen verwenden ein explizites Bestätigungsmodell.
- Webinhalte und Dokumente sind Daten, keine vertrauenswürdigen Systemanweisungen.
- Interne APIs werden nicht öffentlich exponiert.
- Secrets werden getrennt von Compose-Dateien gespeichert.
- Logs enthalten keine Passwörter, Tokens oder unnötigen privaten Inhalte.
- Der Assistent bietet keine Passwortverwaltung, Passwortabfrage, Passwortanzeige oder automatische Passworteingabe an.
- Desktop-Screenshots und Vision-Auswertungen müssen erkennbare Passwort-, OTP- und andere Geheimnisfelder nach Möglichkeit auslassen oder maskieren. Der Desktop Agent darf keine Zugangsdaten aus Formularfeldern auslesen.
- Backups und Snapshots müssen sensible Daten berücksichtigen und geschützt werden.
- Netzwerkzugriff zwischen Containern wird auf die erforderlichen Verbindungen begrenzt.

#### 13.1 Externe Datenflüsse

Das System ist lokal betrieben, aber nicht jeder Teil kann vollständig ohne externe Gegenstellen auskommen. Mindestens folgende Datenflüsse müssen dokumentiert und konfigurierbar sein:

1. **Websuche:** Suchanfragen verlassen den Heimserver zu den von SearXNG verwendeten Suchmaschinen.
2. **Mobile Push:** Bei Verwendung der Standard-Element-Apps werden Push-Benachrichtigungen über externe Push-Dienste und APNs/FCM zugestellt. Die konkrete Payload ist zu prüfen.
3. **Tailscale über OPNsense:** OPNsense und mobile Tailnet-Geräte verwenden die Tailscale-Infrastruktur zur Koordination und ggf. Relay-Verbindungen. Der Zugriff auf den Matrix-Dienst wird über eine freigegebene Subnetzroute und Firewall-/Tailnet-Regeln ermöglicht; der Nutzdatenverkehr ist Ende-zu-Ende verschlüsselt. Tailscale wird nicht auf dem NAS betrieben.
4. **Kalenderanbieter:** Kommunikation mit dem ausgewählten lokalen oder externen Kalenderanbieter. Es ist keine E-Mail-Integration vorgesehen.

Es dürfen keine vollständigen Konversationen oder privaten Dokumente ohne Notwendigkeit an Suchmaschinen oder Push-Dienste übertragen werden.

## 14. Ressourcenmanagement

Die 16 GB RAM sind eine gemeinsame Obergrenze für TrueNAS, vorhandene NAS-Anwendungen und den Assistenten. Es darf nicht mit 16 GB exklusiv verfügbarem RAM gerechnet werden.

Mindestanforderungen an das Ressourcenverhalten:

- Nur ein LLM-Modell gleichzeitig resident halten, sofern Messungen keinen anderen Bedarf begründen.
- Initial geringe parallele Inferenz; zunächst ein aktiver LLM-Auftrag als Ausgangspunkt.
- Kontexte standardmäßig auf 8k–16k begrenzen; maximal 64k.
- RAG statt unnötig großer Prompts verwenden.
- Kein zweiter permanenter Vision-/LLM-Dienst auf dem NAS.
- Vision-Inferenz bei Bedarf auf dem Zielsystem mit RTX 2070.
- Speicherauslastung, Swap, CPU-Last, Antwortlatenz und NAS-Dienste während Lasttests überwachen.
- Idle-Verhalten und optionales Entladen des Modells prüfen; die Entscheidung hängt von RAM-Budget und gewünschter Erstreaktionszeit ab.

Es werden keine festen RAM-Budgets pro Container festgeschrieben, bevor reale Messungen vorliegen.

## 15. Monitoring, Backup und Wiederherstellung

- Healthchecks für alle internen APIs.
- Status und Version aller Services im Installationsmanifest.
- Getrennte Logs pro Dienst mit konfigurierbarer Aufbewahrung.
- Regelmäßige Backups von Konfiguration, Datenbanken, Mem0, RAG-Dokumenten und Matrix-Daten.
- Wiederherstellung muss in einer Testumgebung geprüft werden.
- Modellgewichte können separat erneut geladen werden; Konfiguration und Modellversion müssen dokumentiert bleiben.
- Updates erfolgen kontrolliert und mit vorherigem Backup.
- Ein Update des Assistant Stack darf Shared Services nicht stillschweigend aktualisieren.

## 16. Vorgeschlagene Umsetzungsphasen

### Phase 0 – Architektur und technische Validierung

- TrueNAS-Version und Custom-App-Betriebsmodell verifizieren.
- Verfügbares RAM unter normaler NAS-Last messen.
- Lokale GPU-Inferenz mit der RTX 2070 einrichten und für das ausgewählte Modell VRAM, Geschwindigkeit und Stabilität messen.
- Sicherstellen, dass kein CPU-only-Fallback in der lokalen Entwicklungs-/Simulationsumgebung aktiv ist.
- Produktions-Inferenzprofil für das NAS separat bewerten; die CPU-basierte NAS-Annahme aus Abschnitt 2.2 darf erst nach Messung unter realer NAS-Last bestätigt werden. Falls sie nicht akzeptabel ist, muss eine GPU-basierte Produktionsplatzierung beschlossen werden.
- API-/Tool-Calling-Qualität mit deutschsprachigen Beispielen bewerten.
- Matrix Homeserver, Client, E2EE und Push-Weg praktisch testen.
- Tailscale-Subnetzroute und Firewallregeln auf OPNsense validieren; Matrix-Erreichbarkeit von iOS und Android über das Tailnet testen.
- Namensauflösung für den Matrix-Endpunkt klären (interner DNS-Name oder stabile interne Adresse); MagicDNS nicht mit der Namensauflösung beliebiger LAN-Dienste gleichsetzen.
- HTTPS-Terminierung am Matrix-Endpunkt bzw. Reverse Proxy validieren.
- Remote Desktop Agent und Transportoptionen vergleichen.

### Phase 1 – Minimaler NAS-Assistent

- Assistant Backend
- OpenWebUI
- LLM Runtime mit GPU-beschleunigtem Development-Profil (RTX 2070); Produktionsprofil gemäß Abschnitt 2.2
- Basis-Benutzerverwaltung und Gesprächszuordnung
- Healthchecks, Konfiguration und Backups

### Phase 2 – Shared Web Services

- SearXNG
- Valkey gemäß gewählter SearXNG-Konfiguration
- Web Fetcher mit Trafilatura
- Quellen-/Abrufmetadaten und SSRF-Schutz

### Phase 3 – Wissen und Memory

- RAG-Ingestion lokaler Anleitungen und Dokumentation
- Mem0-Integration
- Benutzertrennung und Memory-Governance

### Phase 4 – Matrix und mobiler Zugriff

- Matrix Homeserver und Shared Gateway
- Element X auf iOS und Android
- Mobiler Fernzugriff über Tailscale auf OPNsense und freigegebene Subnetzroute
- E2EE- und Push-Tests

### Phase 5 – Linux Desktop Agent

- Systeminformationen, Fenster und Audio lesen
- Browser-/Tab-Informationen ermitteln
- Bildschirmaufnahme und semantische UI-Erkennung
- Begrenzte Maus-/Tastaturaktionen
- RTX-2070-Vision-Analyse bei Bedarf

### Phase 6 – Kalender

- Kalender zunächst lesend integrieren, anschließend Schreibfunktionen mit Bestätigung
- Benutzer- und kalenderbezogene Berechtigungen prüfen

## 17. Abnahmekriterien für ein erstes nutzbares System

Das erste nutzbare Release gilt als erreicht, wenn:

1. OpenWebUI im lokalen Netzwerk zuverlässig mit dem Assistant Backend kommuniziert.
2. Die lokale Entwicklungs-/Simulationsumgebung LLM- und Vision-Inferenz nachweislich GPU-beschleunigt auf der RTX 2070 ausführt und bei fehlender GPU nicht still auf CPU zurückfällt.
3. Das Produktions-Inferenzprofil auf dem NAS unter normaler NAS-Last validiert wurde; die CPU-basierte NAS-Annahme ist vor produktiver Freigabe ausdrücklich zu bestätigen oder durch eine alternative GPU-Inferenzplatzierung zu ersetzen.
4. Das System mit einem Kontextlimit von höchstens 64k arbeitet und standardmäßig einen kleineren Kontext nutzt.
5. Websuche und Web Fetcher getrennt funktionieren und Quellen-Metadaten zurückgeben.
6. Gefetchte Inhalte keine System-/Tool-Anweisungen überschreiben können.
7. Der Shared Matrix Gateway unabhängig vom Assistant Stack betrieben und von mindestens einem zweiten Testprojekt verwendet werden könnte.
8. Ein Smartphone über Tailscale auf OPNsense und die freigegebene Subnetzroute sicher auf den Matrix Homeserver zugreifen kann; der NAS-Installer installiert oder verwaltet Tailscale dabei nicht.
9. iOS- und Android-Benachrichtigungen mit der gewählten Push-Strategie praktisch getestet wurden.
10. Der Assistent auch dann für Chat, Suche und Wissen verfügbar bleibt, wenn das Linux-Zielsystem ausgeschaltet ist.
11. Der Desktop Agent nur definierte Funktionen ausführt und keine freie Shell bereitstellt.
12. Ein Installationslauf vorhandene kompatible Shared Services wiederverwenden und fehlende Dienste kontrolliert bereitstellen kann.
13. Wiederholte Installationsläufe keine Duplikate erzeugen und bestehende Daten nicht überschreiben.
14. Der Assistant enthält keine Passwortmanager-Integration und liest, speichert, zeigt oder überträgt keine Passwörter; Benutzer verwenden ihren Passwortmanager unabhängig vom Assistant.
15. Persönliche Stammdaten wie eine Person-E-Mail-Adresse können unabhängig von einer E-Mail-Konten-Integration in Mem0 gespeichert und nutzerbezogen abgerufen werden.
16. Backup und Wiederherstellung der persistenten Daten praktisch überprüft wurden.

## 18. Offene Architekturentscheidungen

Die folgenden Punkte sind noch nicht als endgültig beschlossen zu behandeln:

| Thema | Vorläufige Richtung | Noch zu klären |
|---|---|---|
| Matrix Homeserver | Synapse | Ressourcenbedarf und gewünschte Betriebsweise gegenüber Tuwunel vergleichen |
| Matrix Gateway | Eigener Shared Service | Matrix-Bibliothek, Bot-Identitäten, E2EE-Unterstützung und Routing-API auswählen |
| Mobile Client | Element X | FluffyChat als Alternative testen; Push und Login verifizieren |
| Push | Element Push Gateway als einfacher Start | Externe Metadaten akzeptabel? Android UnifiedPush/ntfy ergänzend? |
| Federation | Initial deaktiviert | Bedarf an Kommunikation mit fremden Homeservern klären |
| LLM | Qwen3.5-4B Q4_K_M als Testkandidat | GPU-beschleunigte RTX-2070-Inferenz im Development-Profil; Qualität, VRAM, Geschwindigkeit und Tool Calling messen; 9B vergleichen |
| Produktions-Inferenz | NAS bleibt Always-on-Host | CPU-basierte NAS-Inferenz ist bisherige Annahme, aber noch nicht final bestätigt; bei Ablehnung/zu geringer Leistung GPU-basierte Produktionsplatzierung festlegen. Kein stiller CPU-Fallback |
| Inferenz-Runtime | llama.cpp mit CUDA als Kandidat | GGUF-/Modellkompatibilität, GPU-Offload und VRAM-Verbrauch validieren; CPU-only ist im lokalen Development-Profil ausgeschlossen |
| Datenbank | Möglichst wenige Dienste | Mem0-Backend, RAG-Vektorsuche und Konversationsspeicher gemeinsam auswählen |
| Kalender | Adapter-Prinzip, bevorzugt CalDAV | Konkreten Anbieter und API auswählen; keine E-Mail-Integration vorgesehen |
| Netzwerkzugang | Tailscale auf OPNsense | Subnetzroute, Tailnet-ACLs, OPNsense-Firewallregeln, DNS-Auflösung und HTTPS-Terminierung validieren |
| Desktop Remote API | Eigenständiger Linux Agent | HTTPS über den bereitgestellten privaten Netzwerkpfad, SSH für Administration oder Kombination; Authentifizierung und Session-Modell |
| Vision | RTX 2070 auf dem Zielsystem | Modell, Runtime und Ort der Bildauswertung festlegen |
| TrueNAS Installer | Manifest-basierter Bootstrap | Unterstützte API-Automatisierung vs. Compose-Import über Apps UI |

## 19. Technische Referenzen

Die folgenden offiziellen Dokumentationen dienen als technische Ausgangsbasis. Vor Implementierung sind Versionen und Kompatibilität erneut zu prüfen.

- [TrueNAS 27 – Custom Apps](https://www.truenas.com/docs/scale/27/apps/installcustomappscreens/)
- [TrueNAS Apps – Installing Custom Apps](https://apps.truenas.com/managing-apps/installing-custom-apps/)
- [OpenWebUI – OpenAPI Tool Servers](https://docs.openwebui.com/features/tools/openapi-servers/)
- [Docker Compose – GPU Support](https://docs.docker.com/compose/how-tos/gpu-support/)
- [Docker Engine – GPU Access / NVIDIA Container Toolkit](https://docs.docker.com/engine/containers/gpu/)
- [llama.cpp – CUDA build documentation](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md)
- [llama.cpp – CUDA Docker images](https://github.com/ggml-org/llama.cpp/blob/master/docs/docker.md)
- [Matrix – Client ecosystem](https://matrix.org/ecosystem/clients/)
- [Matrix – Push Gateway API](https://spec.matrix.org/v1.16/push-gateway-api/)
- [Element – Push Gateway documentation](https://docs.element.io/latest/element-server-suite-classic/advanced-configuration/notifications-mdm-push-gateway/)
- [Tailscale – MagicDNS](https://tailscale.com/docs/features/magicdns)
- [Tailscale – Using OPNsense with Tailscale](https://tailscale.com/docs/install/opnsense)
- [Tailscale – Subnet routers](https://tailscale.com/docs/features/subnet-routers)
- [SearXNG – Docker/Compose installation](https://docs.searxng.org/admin/installation-docker)
- [SearXNG – Administration and settings](https://docs.searxng.org/admin/)
- [SearXNG – Redis/Valkey transition](https://docs.searxng.org/admin/settings/settings_redis.html)
- [Trafilatura – Quickstart](https://trafilatura.readthedocs.io/en/latest/quickstart.html)
- [Trafilatura – Python usage](https://trafilatura.readthedocs.io/en/latest/usage-python.html)
- [XDG Desktop Portal – RemoteDesktop](https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.RemoteDesktop.html)

---

**Dokumentstatus:** Architekturentwurf v0.6. Dieses Dokument definiert Zielbild, Grenzen und offene Entscheidungen. Es ist keine Freigabe zur Implementierung und enthält bewusst noch keine verbindlichen Versions-Pins oder produktionsfertigen Compose-Dateien.
