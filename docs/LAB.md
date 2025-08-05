# LAB: Monitoreo de modelos en Vertex AI (on-demand)

Este documento resume el flujo realizado, comandos y resultados con **IDs reales** de la ejecución.

## 0) Contexto
- **Proyecto:** `qwiklabs-gcp-02-a7c94d4bebd3` (numérico: `106072530973`)
- **Región:** `us-west1`
- **Bucket:** `gs://vertex-mm-bucket-qwiklabs-gcp-02-a7c94d4bebd3`

> **Compatibilidad:** se fijó `protobuf==3.20.3` antes de importar `google-cloud-aiplatform` (evita error *Descriptors cannot be created directly*).

## 1) Modelo y Registry
- **Modelo subido:** `projects/106072530973/locations/us-west1/models/7607903582628610048@1`
- Imagen de inferencia: `us-docker.pkg.dev/cloud-aiplatform/prediction/tf2-cpu.2-5:latest`
- `sync=True` para esperar la creación.

## 2) Schema y dataset de entrenamiento
- Esquema explícito con `ModelMonitoringSchema` (features, ground truth y predicción).
- Copia del dataset de entrenamiento al bucket:
  - `gs://cloud-samples-data/vertex-ai/model-monitoring/churn/churn_training.csv`
  → `gs://vertex-mm-bucket-qwiklabs-gcp-02-a7c94d4bebd3/model-monitoring/churn/churn_training.csv`

## 3) Creación del Model Monitor
- **Monitor ID:** `2855985851194671104`
- Incluye `training_dataset` y `model_monitoring_schema`.
- Notificación por email a `santiagobc53@gmail.com`.
- `OUTPUT_SPEC` apuntando al bucket del lab.

## 4) Objetivos del monitoreo
- **Feature drift:** `Jensen-Shannon (num)`, `L∞ (cat)`. Thresholds por defecto y específicos:
  - `country (L∞) > 0.003`, `cnt_user_engagement (JSD) > 0.004`.
- **Prediction output drift:** `Jensen-Shannon / L∞` con defaults `0.1`.
- **Feature attribution drift:** `FeatureAttributionSpec` + `EXPLANATION_SPEC` (Sampled Shapley, `path_count=2`).

## 5) Batch Prediction Jobs
- **Batch 1:** `.../batchPredictionJobs/2008496307278184448` → `SUCCEEDED`
- **Batch 2:** `.../batchPredictionJobs/2855173037223837696` → `SUCCEEDED`

## 6) Model Monitoring Jobs
- **Job 1 (train vs batch1, feature drift):**  
  `.../modelMonitoringJobs/8969903820326830080` → **SUCCEEDED**
- **Job 2 (batch1 vs batch2, feature + output drift):**  
  `.../modelMonitoringJobs/6988319984283811840`
- **Job 3 (feature attribution drift, baseline JSONL vs batch2):**  
  `.../modelMonitoringJobs/863424491059937280`

## 7) Resultados (extractos relevantes)

### 7.1 Feature drift — Job 1 (Entrenamiento vs Batch 1)
- **Numéricas (JSD > 0.3):** `cnt_spend_virtual_currency=0.3326`, `cnt_level_end_quickplay=0.3436`, `cnt_level_reset_quickplay=0.4986`, `cnt_post_score=0.3526`, `cnt_ad_reward=0.6721`, `cnt_level_start_quickplay=0.3635`, `cnt_challenge_a_friend=0.7378`, `cnt_completed_5_levels=0.5493`, `cnt_use_extra_steps=0.3907`, `cnt_level_complete_quickplay=0.4811`.
- **Categórica (L∞):** `country=0.0168421` (máx. dif.: **Taiwan**) > 0.003.
- **Override (JSD > 0.004):** `cnt_user_engagement=0.0930`.

### 7.2 Feature drift — Job 2 (Batch 1 vs Batch 2)
- **Numéricas (JSD):** `cnt_completed_5_levels=0.3208`, `cnt_post_score=0.3582`, `cnt_level_start_quickplay=0.3691`, `cnt_level_reset_quickplay=0.4994`, `cnt_ad_reward=0.5218`, `cnt_challenge_a_friend=0.3221`, `cnt_level_complete_quickplay=0.4844`, `cnt_user_engagement=0.1022` (> 0.004), `julianday=0.3461`, `cnt_level_end_quickplay=0.3542`.
- **Categóricas (L∞):** `month=0.2393` (> 0.2), `country=0.0455` (máx. dif.: **India**) (> 0.003), `operating_system=0.522` (máx. dif.: **ANDROID**) (> 0.2).

### 7.3 Output drift — Job 2 (Predicción)
- `predicted_churned` **L∞=0.2328** (> 0.1), valor con mayor diferencia: **1**.

### 7.4 Feature attribution drift — Job 3
- Ejecutado con **Explainable AI** (Sampled Shapley, `path_count=2`) usando baseline `churn_no_ground_truth.jsonl` y target `batch_prediction_job_2`.  
- La verificación se realizó desde la consola y el bucket (generación de artefactos bajo `model_monitoring/<monitor_id>/...`).

## 8) Limpieza
- Eliminación de recursos tras aprobar el lab:
  - `my_model_monitor.delete(force=True)`
  - `model.delete()`

## 9) Observaciones
- La UI de **Model monitoring** puede tardar en mostrar jobs; verificar también por notebook/GCS.
- Jobs on-demand pueden demorar varios minutos; usar “polling” de estado ayuda a gestionar el tiempo del lab.
