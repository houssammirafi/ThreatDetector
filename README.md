# ThreatDetector — Java Behavioral Anomaly Analytics Engine

Lightweight **Java** insider-threat detection engine that computes per-employee historical baselines (mean, variance, and standard deviation of transferred data volume and activity hour) and flags anomalous access or potential data exfiltration via statistical **Z-score** thresholds.  
Backed by embedded **SQLite (JDBC)** persistence with automatic seed data and an interactive **Java Swing** monitoring interface alongside a CLI test harness.

> **Repository Scope:** This repository preserves the standalone `feature/analytics-engine` Java module I developed (`BaselineProfile`, `DeviationAnalyzer`, `DatabaseManager`, and the initial Swing `DesktopApp`). The full collaborative team repository with subsequent UI redesigns and merged fixes lives at [`saadobr/InsiderThreatDetector`](https://github.com/saadobr/InsiderThreatDetector).

---

## Preview

<!-- TODO: Add 1-2 UI screenshots here (Swing DesktopApp activity table, baseline stats panel, and SOC alerts console) -->

---

## System Architecture

```mermaid
flowchart LR
    subgraph Input["Activity Ingestion & Interfaces"]
        UI["DesktopApp (Java Swing Console)"]
        CLI["Main (Interactive CLI Harness)"]
        Model["UserActivity (employeeId, actionType, dataVolumeMb, timestamp)"]
    end

    subgraph Storage["Embedded Persistence (db/)"]
        DBMgr["DatabaseManager (JDBC + Auto-Seeding)"]
        SQLite[("SQLite (data/threat_detector.db · user_activities)")]
        DBMgr <--> SQLite
    end

    subgraph Analytics["Statistical Anomaly Engine (analytics/)"]
        Baseline["BaselineProfile (Mean, Variance, StdDev for Volume & Hour)"]
        Analyzer["DeviationAnalyzer (Z-Score & Context Risk Rules)"]
        Baseline --> Analyzer
    end

    subgraph Output["SOC Alerting (logging/)"]
        Logger["AlertLogger (Timestamped Severity Output)"]
    end

    UI --> Model
    CLI --> Model
    UI <--> DBMgr
    DBMgr -->|"Per-employee history"| Baseline
    Model -->|"Candidate event"| Analyzer
    Analyzer -->|"CRITICAL / HIGH / MEDIUM / LOW"| Logger
    Logger --> UI
```

---

## Key Engineering Decisions

- **Per-Employee Statistical Baselines (`BaselineProfile`):** Computes individual mean, variance, and standard deviation over each employee's historical `dataVolumeMb` and activity hour rather than applying a brittle global threshold. A `MIN_STD_DEV = 1e-4` floor prevents division-by-zero when historical observations are constant or sparse.
- **Tiered Z-Score & Contextual Risk Classification (`DeviationAnalyzer`):** Combines standardized deviations (`volumeZScore`, `hourZScore`) with domain context — specifically `SENSITIVE_FOLDER_ACCESS` actions and off-hours activity (`< 06:00` or `>= 22:00`) — to classify anomalies into four actionable SOC severity tiers.
- **Zero-Server SQLite Persistence (`DatabaseManager`):** Uses standard JDBC with parameterized `PreparedStatement` inserts into `data/threat_detector.db`, auto-creating the `user_activities` table and seeding multi-day baseline company activity when empty so the application runs immediately without external DB setup.
- **Modular Core Package Layout:** Separates domain models (`model`), statistical profiling/detection (`analytics`), JDBC storage (`db`), SOC formatting (`logging`), and UI/CLI entry points (`ui`, `cli`) with zero framework overhead beyond the JDK and `sqlite-jdbc`.

---

## Verified Detection Rules (`DeviationAnalyzer.java`)

| Severity | Trigger Condition | Interpretation |
| --- | --- | --- |
| `CRITICAL` | `volumeZScore > 2.5` **and** (`SENSITIVE_FOLDER_ACCESS` or off-hours `< 06h / >= 22h`) | High-confidence potential exfiltration |
| `HIGH` | `volumeZScore > 2.5` | Severe data-volume spike vs. employee baseline |
| `MEDIUM` | `volumeZScore > 2.0`, or (off-hours **and** `hourZScore > 2.0`), or no baseline exists | Behavioral / temporal drift or unprofiled employee |
| `LOW` | `SENSITIVE_FOLDER_ACCESS` within normal volume & hours | Routine sensitive-resource audit notice |

---

## Tech Stack & Project Structure

| Layer | Technologies |
| --- | --- |
| **Language & Runtime** | `Java 17+` (uses Java text blocks & `Stream.toList()`) |
| **Persistence** | `SQLite` `JDBC` (`sqlite-jdbc`) |
| **Desktop & CLI** | `Java Swing` `AWT` `Standard Library CLI` |

```text
ThreatDetector/
└── src/com/insider/
    ├── analytics/
    │   ├── BaselineProfile.java     # Per-employee mean, variance & std-dev computation
    │   └── DeviationAnalyzer.java   # Z-score + off-hours + sensitive-access rule engine
    ├── db/
    │   └── DatabaseManager.java     # SQLite schema init, fictional company seed data & CRUD
    ├── logging/
    │   └── AlertLogger.java         # Timestamped SOC alert formatter
    ├── model/
    │   └── UserActivity.java        # Core employee activity entity
    ├── ui/
    │   └── DesktopApp.java          # Interactive Swing UI (activity entry, baseline stats & alerts)
    └── cli/
        └── Main.java                # Minimal CLI test harness
```

---

## Quick Start

### Prerequisites
- **JDK 17+** (`javac` and `java` on `PATH`)
- **SQLite JDBC driver JAR** (e.g., `sqlite-jdbc-3.x.x.jar` from [xerial/sqlite-jdbc](https://github.com/xerial/sqlite-jdbc/releases) placed in `lib/`)

### Compile & Run the Swing Desktop Console

**Windows (PowerShell):**
```powershell
mkdir bin -Force
javac -d bin (Get-ChildItem -Recurse -Filter *.java src | ForEach-Object { $_.FullName })
java -cp "bin;lib\sqlite-jdbc.jar" com.insider.ui.DesktopApp
```

**Linux / macOS:**
```bash
mkdir -p bin
javac -d bin $(find src -name "*.java")
java -cp "bin:lib/sqlite-jdbc.jar" com.insider.ui.DesktopApp
```

- On first run, `DatabaseManager` automatically creates `data/threat_detector.db` and populates multi-day employee baseline records.
- To run the minimal CLI harness instead (no JDBC JAR required): `java -cp bin com.insider.cli.Main`.
