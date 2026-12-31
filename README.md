# 🎧 Spotify: End-to-End Azure Data Engineering Platform

Architected a metadata-driven Azure lakehouse that moves Spotify streaming data from **Azure SQL DB** to **analytics-ready Gold tables**, using Azure Data Factory, ADLS Gen2, Azure Databricks, Auto Loader, Lakeflow (Delta Live Tables) and Unity Catalog, with medallion layering, CDC-based incremental loading, backfilling, SCD Type 2 history and failure alerting.

![Azure](https://img.shields.io/badge/☁️_Microsoft_Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Data Factory](https://img.shields.io/badge/🏭_Data_Factory-0062AD?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Azure SQL](https://img.shields.io/badge/🗃️_Azure_SQL_DB-CC2927?style=for-the-badge&logo=microsoftazure&logoColor=white)
![ADLS Gen2](https://img.shields.io/badge/🗄️_ADLS_Gen2-00A4EF?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Logic Apps](https://img.shields.io/badge/📧_Logic_Apps-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Databricks](https://img.shields.io/badge/🧱_Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white)
![Unity Catalog](https://img.shields.io/badge/🛡️_Unity_Catalog-5E5E5E?style=for-the-badge&logo=databricks&logoColor=white)
![PySpark](https://img.shields.io/badge/⚡_PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Auto Loader](https://img.shields.io/badge/🔄_Auto_Loader-FF6F00?style=for-the-badge&logo=apachespark&logoColor=white)
![Delta Lake](https://img.shields.io/badge/🔺_Delta_Lake-00ADD4?style=for-the-badge&logo=delta&logoColor=white)
![Lakeflow DLT](https://img.shields.io/badge/🌊_Delta_Live_Tables-7B42BC?style=for-the-badge&logo=databricks&logoColor=white)
![Python](https://img.shields.io/badge/🐍_Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jinja2](https://img.shields.io/badge/🧩_Jinja2-B41717?style=for-the-badge&logo=jinja&logoColor=white)
![SQL](https://img.shields.io/badge/🧮_T--SQL-4B5563?style=for-the-badge)
![Bundles](https://img.shields.io/badge/📦_Asset_Bundles_CI%2FCD-2E7D32?style=for-the-badge&logo=databricks&logoColor=white)
![Medallion](https://img.shields.io/badge/🥉🥈🥇_Medallion-8A2BE2?style=for-the-badge)
![Star Schema](https://img.shields.io/badge/⭐_Star_Schema-F2C811?style=for-the-badge)
![GitHub](https://img.shields.io/badge/🌿_GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

---

## 🎯 Project Summary

1. 🗃️ **Source:** five tables in Azure SQL DB receive data incrementally
2. 💧 **Ingest:** one ADF pipeline loops over all tables and copies only new rows to Bronze
3. ⏪ **Backfill:** any table can be reloaded from a chosen date
4. 📧 **Alert:** a Logic App sends an email when the pipeline fails
5. 🥈 **Refine:** Auto Loader and PySpark move data into Silver
6. 🥇 **Model:** Delta Live Tables publishes Gold with SCD Type 2 history
7. 📦 **Ship:** Databricks Asset Bundles support CI/CD

### 📂 Source tables

| Table | Role | Change-tracking column |
|---|---|---|
| 👤 `DimUser` | Dimension | `updated_at` |
| 🎵 `DimTrack` | Dimension | `updated_at` |
| 📅 `DimDate` | Dimension | `date` |
| 🎤 `DimArtist` | Dimension | `updated_at` |
| ▶️ `FactStream` | Fact | `stream_timestamp` |

---

## 🏛️ Solution Architecture

```mermaid
flowchart LR
    SQL[("🗃️ Azure SQL DB<br/>5 tables")] --> ADF["🏭 ADF<br/>Incremental_Ingestion"]
    ADF --> B[("🥉 Bronze<br/>Parquet")]
    B --> AL["🔄 Auto Loader<br/>+ PySpark"]
    AL --> S[("🥈 Silver<br/>Delta")]
    S --> DLT["🌊 Delta Live Tables"]
    DLT --> G[("🥇 Gold<br/>Star schema")]
    G --> BI["📊 Business team"]
    ADF -. on failure .-> LA["📧 Logic App"]
    UC["🛡️ Unity Catalog"] -. governs .-> B
    UC -. governs .-> S
    UC -. governs .-> G
    GIT["🌿 GitHub"] -. version control .-> ADF
    DAB["📦 Asset Bundles"] -. deploys .-> DLT
```

<!-- Add your screenshot: ![Azure resources](utils/resources.png) -->

### 🧩 Component responsibilities

| Component | Role |
|---|---|
| **Azure SQL Database** `VIVDB` | Operational source |
| **Azure Data Factory** | Incremental ingestion, looping, backfill |
| **ADLS Gen2** `vivstandardisedzone` | Lake with `bronze`, `silver`, `gold` containers |
| **Logic Apps** | Email alert on failure |
| **Azure Databricks** | Spark compute and pipelines |
| **Unity Catalog** | Metastore, catalog, external locations |
| **Access Connector** | Managed identity for storage access |
| **GitHub** | Version control |

### 🧱 Design principles

- 🥉🥈🥇 **Medallion layering:** each layer has one clear job
- 🔁 **Metadata-driven:** one pipeline serves five tables
- 💧 **Incremental by design:** a saved CDC value limits each load
- 🔐 **Identity over keys:** Databricks reaches the lake with a managed identity
- 🔔 **Observable:** failures reach an inbox

---

## 🔄 End-to-End Flow

```mermaid
sequenceDiagram
    participant ADF as 🏭 ADF
    participant SQL as 🗃️ Azure SQL
    participant L as 🗄️ Data Lake
    participant DB as 🧱 Databricks
    loop For each of 5 tables
        ADF->>L: Read last CDC value
        ADF->>SQL: Query newer rows
        ADF->>L: Write Parquet to Bronze
        alt New data found
            ADF->>SQL: Get MAX of CDC column
            ADF->>L: Save new CDC value
        else No new data
            ADF->>L: Delete header-only file
        end
    end
    DB->>L: Auto Loader reads Bronze
    DB->>L: Write transformed Silver
    DB->>L: DLT builds Gold with SCD2
```

---

## ☁️ Phase 1: Azure Foundation

1. 🆓 Create a free Azure account and get familiar with the portal
2. 📁 Create the resource group `VIVEK_RG`
3. 🗄️ Create the storage account `vivstandardisedzone` with **hierarchical namespace** enabled
4. 📦 Create the containers `bronze`, `silver`, `gold`
5. 🏭 Create an Azure Data Factory and connect it to the project's Git repository
6. 🗃️ Create an Azure SQL Database (`VIVDB`)

```text
vivstandardisedzone
├── bronze
│   ├── DimUser/            ← incremental Parquet files
│   ├── DimUser_cdc/        ← cdc.json + empty.json
│   └── ... same pair for DimTrack, DimDate, DimArtist, FactStream
├── silver
└── gold
```

---

## 🗃️ Phase 2: Source Database

Create `DimUser`, `DimTrack`, `DimDate`, `DimArtist` and `FactStream` in `VIVDB`. Each needs its change-tracking column from the table above.

Then seed every `<table>_cdc` folder with two files:

**`cdc.json`** (starting point, older than any source row)
```json
{ "cdc": "1900-01-01" }
```

**`empty.json`** (a one-row carrier for the new CDC value)
```json
{}
```

---

## 💧 Phase 3: Bronze, Incremental Ingestion

### 🧾 Pipeline: `Incremental_Ingestion`

**Parameter** `loop_input` (Array):

```json
[
  {"schema":"dbo","table":"DimUser",   "cdc_col":"updated_at",      "from_date":""},
  {"schema":"dbo","table":"DimTrack",  "cdc_col":"updated_at",      "from_date":""},
  {"schema":"dbo","table":"DimDate",   "cdc_col":"date",            "from_date":""},
  {"schema":"dbo","table":"DimArtist", "cdc_col":"updated_at",      "from_date":""},
  {"schema":"dbo","table":"FactStream","cdc_col":"stream_timestamp","from_date":""}
]
```

**Variable:** `current` (String)

**ForEach:** *Sequential*, items = `@pipeline().parameters.loop_input`

```mermaid
flowchart LR
    A["🔍 Last CDC<br/>Lookup"] --> C["📋 Azure DB To Datalake<br/>Copy"]
    B["🕒 current<br/>Set variable"] --> C
    C --> D{"❓ If Incremental Data"}
    D -- True --> E["🧮 max_cdc<br/>Script"] --> F["💾 Update Last CDC<br/>Copy"]
    D -- False --> G["🗑️ Delete Empty File"]
```

<!-- Add your screenshot: ![Pipeline](utils/incremental_ingestion.png) -->

### 🔌 Linked services and datasets

| Object | Type | Details |
|---|---|---|
| `ls_datalake` | ADLS Gen2 linked service | `https://vivstandardisedzone.dfs.core.windows.net/` |
| `ls_sqlDB` | Azure SQL linked service | Database `VIVDB` |
| `dynamic_json` | JSON dataset | Parameters `container`, `folder`, `file` |
| `parquet_dynamic` | Parquet dataset | Parameters `container`, `folder`, `file` |
| `ds_sqlDB` | Azure SQL dataset | Used with a query |

Each dynamic dataset maps its path to `@dataset().container`, `@dataset().folder` and `@dataset().file`.

### ⚙️ Activity by activity

**1️⃣ Lookup `Last CDC`:** `dynamic_json` with `bronze` / `@{item().table}_cdc` / `cdc.json`, *First row only* on.

**2️⃣ Set variable `current`:** `@utcNow()`

**3️⃣ Copy `Azure DB To Datalake`**

Source query:
```sql
SELECT * FROM @{item().schema}.@{item().table}
WHERE @{item().cdc_col} > '@{if(empty(item().from_date), activity('Last CDC').output.firstRow.cdc, item().from_date)}'
```

Sink (`parquet_dynamic`):

| Parameter | Value |
|---|---|
| `container` | `bronze` |
| `folder` | `@item().table` |
| `file` | `@concat(item().table,'_',variables('current'))` |

**4️⃣ If Condition `If Incremental Data`**
```text
@greater(activity('Azure DB To Datalake').output.dataRead, 0)
```

**✅ True branch**

Script activity `max_cdc` (query type):
```sql
SELECT MAX(@{item().cdc_col}) AS cdc FROM @{item().schema}.@{item().table}
```

Copy activity `Update Last CDC`:

| Setting | Value |
|---|---|
| Source | `dynamic_json`: `bronze` / `@{item().table}_cdc` / `empty.json` |
| Additional column `cdc` | `@activity('max_cdc').output.resultSets[0].rows[0].cdc` |
| Sink | `dynamic_json`: `bronze` / `@{item().table}_cdc` / `cdc.json` |

**❌ False branch**

Delete activity `Delete Empty File` on `parquet_dynamic`:

| Parameter | Value |
|---|---|
| `container` | `bronze` |
| `folder` | `@item().table` |
| `file` | `@concat(item().table,'_',variables('current'))` |

---

## ⏪ Phase 4: Backfilling

`from_date` overrides the saved CDC value for one run.

| `from_date` | Behaviour |
|---|---|
| `""` | Normal incremental load from `cdc.json` |
| `"2025-01-01"` | Reloads all rows after that date |

```json
{"schema":"dbo","table":"FactStream","cdc_col":"stream_timestamp","from_date":"2025-01-01"}
```

> 💡 To backfill one table, pass an array containing only that table. Backfilled rows are copied again, so downstream layers must handle duplicates.

---

## 📧 Phase 5: Failure Alerts with Logic Apps

```mermaid
flowchart LR
    P["🏭 ADF failure path"] --> W["🌐 Web: Alerts<br/>POST"] --> H["📥 When an HTTP<br/>request is received"] --> M["📧 Send an email V2"]
```

**Web activity `Alerts`:** method `POST`, header `Content-Type: application/json`, body:

```json
{
  "pipeline_name": "@{pipeline().Pipeline}",
  "pipeline_runId": "@{pipeline().RunId}",
  "failure_time": "@{utcNow()}"
}
```

**Logic App trigger schema:**

```json
{
  "type": "object",
  "properties": {
    "pipeline_name":  { "type": "string" },
    "pipeline_runId": { "type": "string" },
    "failure_time":   { "type": "string" }
  }
}
```

Then add **Send an email (V2)** and use the three fields in the subject and body. Save the workflow to generate the URL, and paste it into the Web activity.

> 🔒 **The URL contains an access signature.** Never commit it to a public repository.

---

## 🔐 Phase 6: Silver with Auto Loader

### 🛡️ Governance setup

1. Create the Databricks workspace
2. Create an **Access Connector for Azure Databricks**
3. Grant it **Storage Blob Data Contributor** on `vivstandardisedzone`
4. Create the **Unity Catalog metastore**
5. Create a **storage credential** from the connector
6. Register three **external locations**

```text
abfss://bronze@vivstandardisedzone.dfs.core.windows.net/
abfss://silver@vivstandardisedzone.dfs.core.windows.net/
abfss://gold@vivstandardisedzone.dfs.core.windows.net/
```

```sql
CREATE CATALOG IF NOT EXISTS spotify_cata;
CREATE SCHEMA IF NOT EXISTS spotify_cata.silver;
CREATE SCHEMA IF NOT EXISTS spotify_cata.gold;
```

```mermaid
flowchart LR
    U["👤 User or job"] --> UC["🛡️ Privilege check"] --> EL["📍 External location"] --> SC["🔑 Storage credential"] --> AC["🪪 Access Connector"] --> ST[("🗄️ ADLS Gen2")]
```

### 🔄 Streaming Bronze to Silver

> 📌 The snippets in this section are **reference patterns** for rebuilding. See the repository notebooks for project-specific business rules.

```python
table = "DimArtist"
bronze = "abfss://bronze@vivstandardisedzone.dfs.core.windows.net"
silver = "abfss://silver@vivstandardisedzone.dfs.core.windows.net"

df = (spark.readStream.format("cloudFiles")
      .option("cloudFiles.format", "parquet")
      .option("cloudFiles.schemaLocation", f"{silver}/{table}/checkpoint")
      .option("cloudFiles.schemaEvolutionMode", "addNewColumns")
      .load(f"{bronze}/{table}"))

df = df.drop("_rescued_data").dropDuplicates(["artist_id", "updated_at"])

(df.writeStream
   .outputMode("append")
   .option("checkpointLocation", f"{silver}/{table}/checkpoint")
   .option("path", f"{silver}/{table}/data")
   .trigger(availableNow=True)
   .toTable(f"spotify_cata.silver.{table.lower()}"))
```

### 🐍 Reusable Python utility

```python
class Reusable:
    def drop_columns(self, df, columns):
        return df.drop(*columns)
```

### 🧩 Metadata-driven SQL with Jinja2

```python
from jinja2 import Template

tables = [
    {"name": "spotify_cata.silver.factstream", "alias": "f", "columns": "f.*"},
    {"name": "spotify_cata.silver.dimartist",  "alias": "a", "columns": "a.artist_id AS joined_artist_id",
     "on": "f.artist_id = a.artist_id"},  # adjust join keys to your schema
]

query = Template("""
SELECT {% for t in tables %}{{ t.columns }}{% if not loop.last %}, {% endif %}{% endfor %}
FROM {{ tables[0].name }} AS {{ tables[0].alias }}
{% for t in tables[1:] %}
LEFT JOIN {{ t.name }} AS {{ t.alias }} ON {{ t.on }}
{% endfor %}
""").render(tables=tables)

display(spark.sql(query))
```

Adding a table means adding one dictionary, not rewriting SQL.

---

## 🥇 Phase 7: Gold with Delta Live Tables

Delta Live Tables is now part of **Lakeflow Declarative Pipelines**. The pipeline reads Silver as a stream and keeps history with **SCD Type 2**.

```python
import dlt

@dlt.table
def DimArtist_stg():
    df = spark.readStream.table("spotify_cata.silver.dimartist")
    return df

dlt.create_streaming_table("dimartist")

dlt.create_auto_cdc_flow(
    target = "dimartist",
    source = "dimartist_stg",
    keys = ["artist_id"],
    sequence_by = "updated_at",
    stored_as_scd_type = "2",
    track_history_except_column_list = None,
    name = None,
    once = False,
)
```

> Set the pipeline's target catalog to `spotify_cata` and schema to `gold`. Repeat the pattern for the other tables with their own keys.

### 🔍 Code walkthrough

| Code | What it does |
|---|---|
| `import dlt` | Loads the declarative pipeline API |
| `@dlt.table` | Registers the function's result as a pipeline table |
| `DimArtist_stg()` | Staging table fed by the Silver stream |
| `spark.readStream.table(...)` | Reads only rows not yet processed |
| `create_streaming_table` | Declares the empty target |
| `create_auto_cdc_flow` | Applies inserts and updates to the target |
| `keys` | Identifies one artist |
| `sequence_by` | Orders versions, so late arrivals are placed correctly |
| `stored_as_scd_type="2"` | Keeps every version |
| `track_history_except_column_list=None` | A change in any column creates history |
| `name=None` | Flow takes the target's name |
| `once=False` | Flow keeps processing on every update |

### 🕰️ SCD Type 2 in action

*Illustrative data:*

| artist_id | artist_name | updated_at | __START_AT | __END_AT |
|---|---|---|---|---|
| 7 | Old Name | 2026-01-10 | 2026-01-10 | 2026-06-05 |
| 7 | New Name | 2026-06-05 | 2026-06-05 | `NULL` ✅ current |

```sql
-- Current artists only
SELECT * FROM spotify_cata.gold.dimartist WHERE __END_AT IS NULL;

-- Full history of one artist
SELECT * FROM spotify_cata.gold.dimartist
WHERE artist_id = 7
ORDER BY __START_AT;
```

---

## ⭐ Data Model

```mermaid
erDiagram
    DimUser   ||--o{ FactStream : streams
    DimTrack  ||--o{ FactStream : "is played in"
    DimDate   ||--o{ FactStream : "dates"
    DimArtist ||--o{ FactStream : "is heard in"
```

*Conceptual view. Exact join columns depend on the source schema.*

---

## 📦 Phase 8: CI/CD with Databricks Asset Bundles

Databricks renamed this feature to **Declarative Automation Bundles** in March 2026. The `bundle` CLI commands are unchanged.

📌 *Reference `databricks.yml`:*

```yaml
bundle:
  name: spotify_dab

resources:
  pipelines:
    spotify_gold:
      name: spotify_gold_pipeline
      catalog: spotify_cata
      schema: gold
      serverless: true
      libraries:
        - file:
            path: ./src/gold/dim_artist.py

targets:
  dev:
    mode: development
    default: true
    workspace:
      host: https://<your-workspace>.azuredatabricks.net
```

```bash
databricks bundle validate
databricks bundle deploy -t dev
databricks bundle run -t dev spotify_gold
```

---

## ✅ Rebuild Checklist

- [ ] Resource group, storage account and three containers
- [ ] Data Factory connected to Git
- [ ] Azure SQL DB with five tables
- [ ] `cdc.json` and `empty.json` in five `_cdc` folders
- [ ] Linked services and dynamic datasets
- [ ] `Incremental_Ingestion` pipeline tested twice (second run should copy nothing)
- [ ] Logic App alert tested with a forced failure
- [ ] Access Connector, metastore, credential, external locations
- [ ] Silver Auto Loader notebooks
- [ ] Gold pipeline with SCD Type 2
- [ ] Bundle validated and deployed

---

## 🩺 Troubleshooting Guide

| Symptom | Check |
|---|---|
| Lookup fails | `cdc.json` exists in the `<table>_cdc` folder |
| Empty files pile up in Bronze | Delete activity points to the same folder as the Copy sink |
| CDC value never changes | Script activity name matches `max_cdc` exactly |
| `403` from storage | Role assignment on the Access Connector |
| Stream reprocesses nothing | Expected if no new files; checkpoints remember processed ones |
| Gold stream fails after a Silver rewrite | Streaming sources expect appends; run a full refresh |

---

## 🎓 What I Learned

### 🏗️ Architecture
- **Layers are contracts.** Bronze keeps ingested data, Silver cleans it, Gold serves it.
- **Separate movement from transformation.** ADF moves data; Databricks changes it.
- **Design for reruns.** CDC values, checkpoints and keys decide whether a rerun is safe.

### 🏭 Azure Data Factory
- **Parameterised datasets** replace many near-identical ones.
- **ForEach plus an array** turns one pipeline into a framework.
- **Lookup, Script and If Condition** pass runtime values and control the path.
- **Sequential loops** matter because pipeline variables are shared across iterations.
- **Backfilling** is easy when the start point is a parameter.

### 📧 Monitoring
- A Web activity and a Logic App are enough for email alerts.
- A handled failure path can leave the run marked *Succeeded*, so check how dependencies are wired.

### ⚡ Spark and Databricks
- **Auto Loader** discovers new files and tracks them in a checkpoint.
- **`availableNow`** gives streaming bookkeeping with batch-style cost.
- **PySpark transformations** are lazy until an action or a stream starts.
- **Jinja2** generates SQL from metadata.

### 🔺 Lakehouse modelling
- **Star schema** separates events (`FactStream`) from descriptions (dimensions).
- **SCD Type 1** overwrites; **SCD Type 2** preserves history.
- **Declarative pipelines** let me state the result while the engine handles ordering and upserts.

### 🔐 Security and DevOps
- A **managed identity** means no storage keys in code.
- **Azure RBAC** controls the connector; **Unity Catalog** controls users.
- **Git and bundles** make changes reviewable and repeatable.

### 🧭 Architect's takeaways

| Decision | Benefit | Trade-off |
|---|---|---|
| Metadata-driven loop | Easy to add tables | One failure needs per-table diagnosis |
| Sequential ForEach | Safe shared variable | Slower than parallel |
| CDC value in JSON | Simple, no extra table | Deletes are not detected |
| SCD Type 2 | Full history | More rows and query filters |

---

## 🧠 Knowledge Check

<details>
<summary>❓ Why is the ForEach sequential?</summary>

The `current` variable belongs to the whole pipeline. Parallel iterations could overwrite each other's value.
</details>

<details>
<summary>❓ Why delete a file when there is no new data?</summary>

The Copy activity still writes a header-only file, which adds clutter to Bronze.
</details>

<details>
<summary>❓ What does <code>__END_AT IS NULL</code> mean?</summary>

It marks the current version of a record in an SCD Type 2 table.
</details>

---

## 🔭 Roadmap

- [ ] Capture the upper CDC limit **before** copying, so rows arriving mid-run are not skipped
- [ ] Use `rowsCopied` for the new-data check
- [ ] Schedule with an ADF trigger
- [ ] Add data quality expectations in the Gold pipeline
- [ ] Add automated deployment with GitHub Actions
- [ ] Publish a Power BI dashboard

---

<div align="center">

**🎧 Built by Vivek** · Future Data Architect 🚀

⭐ *If this helped you, consider starring the repository.*

</div>
