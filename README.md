# Vertex AI Model Monitoring Lab

Laboratorio práctico en **Google Cloud Vertex AI** para monitorear un modelo personalizado con **Batch Prediction Jobs**, detección de **feature drift**, **prediction output drift** y **feature attribution drift** (Explainable AI).

## 🎯 Objetivos
- Subir un modelo al **Model Registry**.
- Configurar un **Model Monitor** con esquema explícito.
- Ejecutar 2 **Batch Prediction Jobs** y comparar:
  - **Entrenamiento vs Batch 1** (feature drift).
  - **Batch 1 vs Batch 2** (feature drift + output drift).
- Ejecutar monitoreo de **feature attribution drift** (Sampled Shapley).

## 🧩 Entorno y recursos (ejecución real del lab)
- **Proyecto (ID numérico):** `106072530973`  
- **Project ID (string):** `qwiklabs-gcp-02-a7c94d4bebd3`  
- **Región:** `us-west1`  
- **Bucket GCS:** `gs://vertex-mm-bucket-qwiklabs-gcp-02-a7c94d4bebd3`
- **Modelo en Registry:** `projects/106072530973/locations/us-west1/models/7607903582628610048@1`
- **Model Monitor ID:** `2855985851194671104`
- **Batch Prediction Jobs:**
  - **Batch 1:** `projects/106072530973/locations/us-west1/batchPredictionJobs/2008496307278184448`
  - **Batch 2:** `projects/106072530973/locations/us-west1/batchPredictionJobs/2855173037223837696`
- **Monitoring Jobs:**
  - **Job 1 (train vs batch1, feature drift):** `.../modelMonitoringJobs/8969903820326830080` → `SUCCEEDED`
  - **Job 2 (batch1 vs batch2, feature + output drift):** `.../modelMonitoringJobs/6988319984283811840`
  - **Job 3 (feature attribution drift):** `.../modelMonitoringJobs/863424491059937280`

> **Nota compatibilidad:** en Workbench fue necesario fijar `protobuf==3.20.3` antes de importar `google-cloud-aiplatform` para evitar el error *“Descriptors cannot be created directly”*.

## 🧪 Resultados clave (métricas de drift)

### 1) Feature drift — Entrenamiento vs Batch 1 (Job 1)
**Thresholds**: numérico `Jensen-Shannon > 0.3` (por defecto), categórico `L∞`, y overrides:
- `country`: `L∞ > 0.003`
- `cnt_user_engagement`: `JSD > 0.004`

**Anomalías detectadas (extracto):**
- **Numéricas (JSD):**  
  `cnt_spend_virtual_currency=0.3326`, `cnt_level_end_quickplay=0.3436`,  
  `cnt_level_reset_quickplay=0.4986`, `cnt_post_score=0.3526`,  
  `cnt_ad_reward=0.6721`, `cnt_level_start_quickplay=0.3635`,  
  `cnt_challenge_a_friend=0.7378`, `cnt_completed_5_levels=0.5493`,  
  `cnt_use_extra_steps=0.3907`, `cnt_level_complete_quickplay=0.4811`.
- **Categórica (L∞):**  
  `country=0.0168421` (máx. diferencia: **Taiwan**) > `0.003`.
- **Override (JSD):**  
  `cnt_user_engagement=0.0930` > `0.004`.

### 2) Feature drift — Batch 1 vs Batch 2 (Job 2)
**Anomalías detectadas (extracto):**
- **Numéricas (JSD):**  
  `cnt_completed_5_levels=0.3208`, `cnt_post_score=0.3582`,  
  `cnt_level_start_quickplay=0.3691`, `cnt_level_reset_quickplay=0.4994`,  
  `cnt_ad_reward=0.5218`, `cnt_challenge_a_friend=0.3221`,  
  `cnt_level_complete_quickplay=0.4844`, `cnt_user_engagement=0.1022` (> `0.004`),  
  `julianday=0.3461`, `cnt_level_end_quickplay=0.3542`.
- **Categóricas (L∞):**  
  `month=0.2393` (> `0.2`), `country=0.0455` (máx. diferencia: **India**) (> `0.003`),  
  `operating_system=0.522` (máx. diferencia: **ANDROID**) (> `0.2`).

### 3) Output drift — Predicción (Batch 1 vs Batch 2, Job 2)
- `predicted_churned` **L∞=0.2328** (> `0.1`), valor con mayor diferencia: **1**.

> Las métricas de **feature attribution drift** (Job 3) se ejecutaron con **Explainable AI (Sampled Shapley, path_count=2)** usando el baseline `churn_no_ground_truth.jsonl`. La verificación se realizó desde la consola y el bucket del lab.

## 🛠️ Stack / librerías
- `google-cloud-aiplatform==1.51.0`, `pandas==1.5.3`, `tensorflow-data-validation==1.14.0`
- **Compat:** `protobuf==3.20.3`
- Vertex AI **Workbench** (kernel TF 2-11)

## 🗂️ Estructura
notebooks/
model_monitoring_for_custom_model_batch_prediction_job.ipynb
docs/
LAB.md

markdown
Copiar
Editar

## 🚀 Próximos pasos (ideas)
- Programar monitoreo recurrente y enviar alertas por **Notification Channels** (no solo email).
- Dashboards de monitoreo (Looker Studio / Grafana + BigQuery).
- Afinar umbrales por feature según impacto de negocio.