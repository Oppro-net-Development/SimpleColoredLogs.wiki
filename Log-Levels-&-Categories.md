## 2. 🎨 Log Levels & Categories (148)

Der Logger verfügt über 13 Log-Level und die vollständige Liste von 148 Kategorien für maximale Filterung und Granularität.

### 📊 Die 13 Log Levels im Detail

| Level | Wert | Hauptzweck | Alarmierung |
| :--- | :--- | :--- | :--- |
| **TRACE** | -1 | Sehr detaillierte Debug-Infos. | Nur lokal. |
| **DEBUG** | 0 | Standard Entwickler-Infos, interne Zustände. | Nicht in Produktion. |
| **INFO** | 1 | Erfolgreicher Routine-Ablauf, Zustandsänderungen. | Kein Alarm. |
| **SUCCESS** | 2 | Erfolgreicher Abschluss einer kritischen Operation. | Kein Alarm. |
| **PROCESSING**| 4 | Status: Daten werden aktiv verarbeitet. | Kein Alarm. |
| **NOTICE** | 7 | Wichtiger Hinweis, Konfigurations-Änderung. | Optional. |
| **WARN** | 8 | Potenzielles Problem (z.B. Langsame Query). | Optional. |
| **ERROR** | 9 | Funktionsfehler (z.B. HTTP 4xx). | Sollte beachtet werden. |
| **CRITICAL** | 10 | Dienstkritischer Fehler (z.B. DB-Verbindung verloren). | Sofortiger Alarm (Prio 2). |
| **FATAL** | 11 | Programmabbruch, Anwendung nicht mehr funktionsfähig. | **Höchste Priorität (Prio 1).** |
| **SECURITY** | 12 | Sicherheitsrelevante Vorfälle (z.B. FRAUD). | Hohe Priorität. |

### 🎨 Die 148 Kategorien – Vollständige Aufschlüsselung

#### A. System, Core & Laufzeit (11)

| Kategorie | Verwendungszweck | Kategorie | Verwendungszweck |
| :--- | :--- | :--- | :--- |
| `SYSTEM` | Allgemeine Systemmeldungen. | `RUNTIME` | Fehler in der Laufzeitumgebung. |
| `CONFIG` | Konfigurations-Laden/Änderung. | `COMPILER` | Code-Kompilierung. |
| `AUTH` | Authentifizierung. | `CLI` | Kommandozeilen-Interaktion. |
| `CACHE` | Cache-Hit/Miss/Invalidierung. | `STARTUP` | Startprozesse. |
| `DEPENDENCY` | Verwaltung externer Bibliotheken. | `SHUTDOWN` | Beendigung der Anwendung. |
| `VERSION` | Versions-Dumps. | `MIGRATION` | Schema-Migrationen. |

#### B. Datenbanken, Storage & Assets (10)

| Kategorie | Verwendungszweck | Kategorie | Verwendungszweck |
| :--- | :--- | :--- | :--- |
| `DATABASE` | Allgemeine DB-Aktionen/Verbindung. | `NOSQL` | NoSQL-Operationen (Mongo, Redis). |
| `QUERY` | Ausführung spezifischer Queries. | `RELATIONAL_DB` | Speziell für relationale DBs. |
| `SCHEMA` | Schema-Änderungen. | `TRANSACTION_COMMIT` | Transaktions-Commit-Status. |
| `INDEX` | Index-Erstellung. | `STORAGE` | Cloud-Speicher-Operationen (S3). |
| `VIEW` | Aktualisierung von Views. | `ASSET` | Verwaltung statischer Assets. |

#### C. Networking, API & Kommunikation (12)

| Kategorie | Verwendungszweck | Kategorie | Verwendungszweck |
| :--- | :--- | :--- | :--- |
| `API` | Allgemeine API-Logik. | `GRPC` | gRPC-Kommunikation. |
| `NETWORK` | Allgemeine Netzwerkfehler. | `REST` | RESTful API-Interaktionen. |
| `HTTP` | Niedrigstufige HTTP-Anfragen. | `LOAD_BALANCER` | Load Balancer-Zustand. |
| `WEBSOCKET` | Verbindungs-Status. | `REVERSE_PROXY` | Proxy-Weiterleitungen. |
| `DNS` | DNS-Auflösungsfehler. | `CDN` | Content Delivery Network-Status. |
| `GRAPHQL` | GraphQL Query-Verarbeitung. | `GEOLOCATION` | Standortbasierte Abfragen. |

#### D. Sicherheit, Risiko & Compliance (11)

| Kategorie | Verwendungszweck | Kategorie | Verwendungszweck |
| :--- | :--- | :--- | :--- |
| `SECURITY` | Allgemeine Sicherheitswarnungen. | `COMPLIANCE` | Einhaltung gesetzlicher Vorschriften. |
| `FRAUD` | Betrugsversuche oder Mustererkennung. | `GDPR` | DSGVO-spezifische Aktionen. |
| `AUDIT` | Protokollierung kritischer Aktionen. | `HIPAA` | HIPAA-Compliance-Logs. |
| `ENCRYPTION` | Verschlüsselungsfehler. | `PCI_DSS` | Kreditkartenverarbeitung. |
| `FIREWALL` | Blockierte Zugriffe. | `IDP` | Identity Provider Logs. |
| `VULNERABILITY` | Erkannte Schwachstellen. | `MFA` | Multi-Faktor-Authentifizierung. |

#### E. DevOps, Infrastruktur & Container (13)

| Kategorie | Verwendungszweck | Kategorie | Verwendungszweck |
| :--- | :--- | :--- | :--- |
| `DEPLOY` | Bereitstellungs-Abläufe. | `CONTAINER` | Allgemeine Container-Logs. |
| `CI_CD` | Continuous Integration/Deployment. | `IAC` | Infrastructure as Code. |
| `DOCKER` | Container-Start/Stopp. | `VPC` | Virtuelle Netzwerk-Änderungen. |
| `KUBERNETES` | Pod-Status, Skalierung. | `AUTOSCALING` | Skalierungsentscheidungen. |
| `SERVERLESS` | Lambda/Functions-Status. | `PROVISION` | Erstellung neuer Ressourcen. |
| `TERRAFORM` | Terraform-Abläufe. | `DEPROVISION` | Zerstörung/Löschung von Ressourcen. |
| `ANSIBLE` | Ansible-Playbooks. | | |

#### F. Data Processing, ETL & Worker (10)

| Kategorie | Verwendungszweck | Kategorie | Verwendungszweck |
| :--- | :--- | :--- | :--- |
| `ETL` | Gesamte Extract-Transform-Load. | `SCHEDULER` | Job-Planungslogik. |
| `PIPELINE` | Spezifische Schritte in einer Datenpipeline. | `STREAM` | Echtzeit-Streaming. |
| `WORKER` | Hintergrund-Worker-Prozesse. | `CRON` | Cronjobs. |
| `BATCH` | Verarbeitung großer Datenmengen. | `MAPPING` | Daten-Mapping. |
| `REPORTING` | Generierung von Berichten. | `TRANSFORM` | Daten-Transformationsschritte. |

#### G. Business Logic & Finanzen (8)

| Kategorie | Verwendungszweck | Kategorie | Verwendungszweck |
| :--- | :--- | :--- | :--- |
| `BUSINESS` | Allgemeine Geschäftslogik. | `ORDER` | Bestellannahme und -status. |
| `WORKFLOW` | Fortschritt durch einen Prozess. | `INVOICE` | Rechnungsstellung und Versand. |
| `TRANSACTION` | Allgemeine Transaktionen. | `PAYMENT` | Zahlungsvorgänge. |
| `ACCOUNTING` | Buchhaltungs-Updates. | `INVENTORY` | Lagerbestands-Updates. |

#### H. User Experience & Frontend (8)

| Kategorie | Verwendungszweck | Kategorie | Verwendungszweck |
| :--- | :--- | :--- | :--- |
| `CLIENT` | Client-seitige Log-Events. | `SPA` | Single Page Application-Routing. |
| `UI` | User Interface-Rendering. | `SSR` | Server-Side Rendering-Prozesse. |
| `UX` | User Experience-Events. | `STATE` | Zustandsverwaltung. |
| `COMPONENT` | Spezifische UI-Komponenten-Aktivität. | `I18N` | Internationalisierung. |

#### I. Monitoring & Observability (6)

| Kategorie | Verwendungszweck | Kategorie | Verwendungszweck |
| :--- | :--- | :--- | :--- |
| `METRICS` | Erfassung oder Export von Zählern. | `MONITORING` | Überwachung von externen Diensten. |
| `PERFORMANCE` | Ergebnisse von Leistungs-Benchmarks. | `TRACING` | Distributed Tracing. |
| `HEALTH` | Gesundheits-Checks des Systems. | `PROFILING` | Ergebnisse der Code-Profilierung. |

#### J. Messaging & Externe Services (10)

| Kategorie | Verwendungszweck | Kategorie | Verwendungszweck |
| :--- | :--- | :--- | :--- |
| `QUEUE` | Allgemeine Warteschlangen. | `KAFKA` | Kafka-Producer/Consumer-Status. |
| `EVENT` | Allgemeine Event-Verarbeitung. | `RABBITMQ` | RabbitMQ-Queue-Operationen. |
| `PUBSUB` | Publish/Subscribe-Messaging. | `REDIS` | Redis-Nachrichten. |
| `EMAIL` | E-Mail-Versand. | `NOTIFICATION` | Allgemeine Benachrichtigungen. |
| `SMS` | SMS-Versand. | `PAYPAL` | PayPal-spezifische Transaktionen. |

#### K. Testing, Qualität & ML (10)

| Kategorie | Verwendungszweck | Kategorie | Verwendungszweck |
| :--- | :--- | :--- | :--- |
| `TEST` | Allgemeine Testläufe. | `LOAD_TEST` | Lasttest-Ergebnisse. |
| `UNITTEST` | Unit-Test-Ergebnisse. | `AI` | Allgemeine KI-Logs. |
| `INTEGRATION` | Integrationstest-Ergebnisse. | `ML` | Machine Learning-Prozesse. |
| `E2E` | End-to-End-Tests. | `TRAINING` | Modell-Trainingsschritte. |
| `MODEL` | Laden oder Speichern von ML-Modellen. | `INFERENCE` | Vorhersagen. |

#### L. Cloud & Drittanbieter-Integrationen (6)

| Kategorie | Verwendungszweck | Kategorie | Verwendungszweck |
| :--- | :--- | :--- | :--- |
| `AWS` | Amazon Web Services-Interaktionen. | `STRIPE` | Stripe-Payment-Gateway-Logs. |
| `GCP` | Google Cloud Platform-Interaktionen. | `SLACK` | Slack-Integration. |
| `AZURE` | Microsoft Azure-Interaktionen. | `TWILIO` | Twilio-Kommunikations-Logs. |

#### M. Discord Bot Specific (24)

| Kategorie | Verwendungszweck | Kategorie | Verwendungszweck |
| :--- | :--- | :--- | :--- |
| `BOT` | Bot-Start/Stopp. | `GUILD` | Server-Beitritte/Verlassen. |
| `GATEWAY` | Heartbeats, API-Verbindung. | `MEMBER` | Member-Updates. |
| `SHARDING` | Shard-Zustandswechsel. | `CHANNEL` | Kanal-Updates. |
| `INTENTS` | Intent-Konfiguration. | `MESSAGE` | Nachrichten-Empfang. |
| `COGS` | Laden/Entladen von Modulen. | `REACTION` | Reaktions-Events. |
| `COMMANDS` | Präfix-Befehls-Ausführung. | `MODERATION` | Kick, Ban, Mute-Logs. |
| `SLASH_CMD` | Slash-Befehls-Ausführung. | `AUTOMOD` | Automatische Moderation. |
| `BUTTON` | Button-Interaktionen. | `PERMISSIONS` | Berechtigungs-Checks. |
| `MODAL` | Modal-Formular-Interaktionen. | `EMBED` | Embed-Generierung. |
| `SELECT_MENU` | Select Menu-Interaktionen. | `WEBHOOK` | Webhook-Logs. |
| `EVENTS` | Allgemeine Discord-Events. | `PRESENCE` | Anwesenheits-Updates. |
| `VOICE` | Sprachkanal-Status. | `RATELIMIT` | API-Rate-Limit-Fehler. |