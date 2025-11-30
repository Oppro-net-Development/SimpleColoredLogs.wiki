## 3. 🧠 Intelligentes Logging & Visuelle Unterscheidung

Dieses Kapitel behandelt die Funktionen, die den Logger "smart" machen, indem sie sich an die Umgebung anpassen und visuelle Cues liefern.

### 💡 1. Adaptive Logging (Self-Throttling)

**Ziel:** Automatische Reduzierung der Log-Lautstärke, um I/O- oder CPU-Engpässe zu vermeiden.



* `Logs.enable_adaptive_logging(noise_threshold: int, level_on_threshold: LogLevel)`: Aktiviert die Funktion. `noise_threshold` ist die Max-Logs/Minute.
* **Self-Healing Alert:** Wenn Logs durch dieses System verworfen werden (`DROP`), loggt der Logger selbstständig eine `NOTICE` in der Kategorie `MONITORING`.

```python
# Bei über 150 Logs/Minute wird automatisch auf LogLevel.WARN geschaltet.
Logs.enable_adaptive_logging(
    noise_threshold=150, 
    level_on_threshold=LogLevel.WARN
)
```

### 🌈 2. Environment-Aware Coloring (Kontextuelle Farben)

Passt die Farbe des Log-Präfixes (Zeitstempel) an die konfigurierte Umgebung an.

| Umgebung (`environment`) | Farbe des Zeitstempels | Visueller Cue |
| :--- | :--- | :--- |
| `DEV` | Gelb | Entwicklung / Debugging |
| `STAGING` | Cyan | Testumgebung, Vorsicht |
| `PROD` | **ROT** | **Höchste Warnstufe: Live-System** |