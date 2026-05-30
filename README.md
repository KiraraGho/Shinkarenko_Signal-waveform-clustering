# Signal Waveform Clustering

## Описание проекта

В проекте исследуется задача кластеризации waveform-сигналов сцинтилляционного детектора без использования размеченных данных.

Для решения задачи использовались:

* baseline correction
* feature engineering
* RobustScaler
* IsolationForest
* PCA
* Gaussian Mixture Model
* Hybrid clustering approach

---

## Лучший результат

Best Kaggle score: **0.47344**

---

## Итоговый pipeline

```python
RobustScaler
→ IsolationForest
→ PCA(6)
→ Hybrid_GMM2_diag_q0.07
→ cluster remapping
```

---

## Основной ноутбук

* `Шинкаренко Кластеризация сигналов.ipynb`

---

## Используемые методы

### Предобработка сигналов

* baseline correction
* peak alignment
* waveform normalization

### Извлечение признаков

* PSD features
* charge integrals
* temporal features
* waveform shape features

### Кластеризация

* KMeans
* Gaussian Mixture Model
* Hybrid GMM clustering
* PCA visualization

---

## Автор

Виктория Шинкаренко группа М25-555
