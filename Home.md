# 1. 🏠 Home: SimpleColoredLogs – Das Produktivitäts-Framework

### Professional Terminal Logger

Der **SimpleColoredLogs** Logger ist ein vollständiges, hochperformantes und erweiterbares Logging-Framework, konzipiert für komplexe Python-Anwendungen und Microservices.

| Feature | Details |
| :--- | :--- |
| **Umfassende Kategorien** | **148** thematisch gruppierte Kategorien (z.B. `FRAUD`, `KUBERNETES`, `I18N`) für präzise Log-Isolation. |
| **Intelligente Steuerung** | **Adaptive Logging** zur dynamischen Reduzierung der Log-Lautstärke unter Last. |
| **Observability Ready** | Natives **Correlation ID** Tracing und **Prometheus Metrics Export** integriert. |
| **Sicherheit (Zero Trust)** | Automatische **Sensitive Data Redaction** von Passwörtern, Tokens und API-Schlüsseln. |
| **Umweltbewusst** | **Environment-Aware Coloring** zur visuellen Unterscheidung von `DEV`, `STAGING` und `PROD`. |

### 📦 Installation

Der Logger ist ein reines Python-Paket und kann einfach über `pip` installiert werden.

```bash
pip install SimpleColoredLogs
```

### 🚀 Quick Start: Basis-Setup

```python
from logs import Logs, LogLevel, Category, LogFormat

# 1. Globale Konfiguration
Logs.configure(
    log_file="api_service.log",
    min_level=LogLevel.DEBUG,
    format_type=LogFormat.JSON,         
    enable_redaction=True,              
    environment="PROD"                  
)

# 2. Log-Beispiele
Logs.info(Category.SYSTEM, "Service erfolgreich gestartet.", version="1.5.0")
Logs.success(Category.DATABASE, "Datenbank-Commit erfolgreich", rows=500)

# 3. Exception-Logging
try:
    process_data()
except Exception as e:
    # Die exception wird automatisch in den Metadaten und im Traceback gespeichert.
    Logs.critical(Category.RUNTIME, "Unerwarteter Fehler im Hauptprozess", exception=e)
```