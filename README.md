# Trustable-Research-data

This repository holds **benchmark outputs** for experiments run with **Trustable**: a spam-vs-ham classification setup that reports standard metrics (accuracy, precision, recall, F1, and true/false positive and negative counts) and **Trustable trust scores** (per-class and aggregate trust distributions).

The artifacts here document **repeatability** and **behavior on unseen data** for the trained model.

## Test 1: Repeated retraining (10,000 runs)

**Goal:** Stress-test stability by **retraining the model again and again**—here, **10,000** independent training runs—and check whether predictions and accuracy stay consistent.

**Figure:** [`images/Retraining.png`](images/Retraining.png)

![Retraining benchmark: 10,000 training runs](images/Retraining.png)

### What the results show

- **Timing:** Per-iteration latency is on the order of **~345 ms** mean (with some slower max outliers); total wall time for the full benchmark is on the order of **~57 minutes** of compute.
- **Accuracy:** Mean accuracy is **~0.9746** across runs, with **zero spread** (min, max, and mean match; standard deviation **0**). Every run lands on the same accuracy.
- **Prediction consistency:** All **10,000** runs produced **identical predictions**, so the pipeline is **deterministic** for this setting.
- **Final evaluation** (aggregated, **4,294** examples): Overall accuracy **~0.9746**. Ham F1 **~0.98**, spam F1 **~0.96**. **True negative:** 2941 (ham as ham); **false positive:** 49 (ham called spam); **false negative:** 60 (spam called ham); **true positive:** 1244 (spam as spam).
- **Trust scores:** Overall mean trust **~0.66** and median **~0.88**; **ham** averages much higher trust (**~0.89**) than **spam** (**~0.12**), which matches a model that is more “certain” on legitimate mail than on spam in this setup.

**Takeaway:** Under repeated retraining, **accuracy and every prediction** are **stable**; Trustable’s trust statistics summarize **confidence asymmetry** between classes.

---

## Test 2: Pre-trained model on unseen (untrained) data

**Goal:** Hold the **already trained** model fixed and evaluate it on data that was **not used in training**—an **untrained / unseen** split—again over **10,000** inference repetitions to check consistency.

**Figure:** [`images/pre%20trained.png`](images/pre%20trained.png)

![Pre-trained model on unseen data: 10,000 inference runs](images/pre%20trained.png)

### What the results show

- **Benchmark header** explicitly labels the run as **untrained dataset** inference (unseen relative to training).
- **Timing:** Mean inference time per full pass is **~44 ms**, with low variance compared to full retraining.
- **Accuracy:** **~0.93475** on every iteration (again **std 0**); **all 10,000** runs agree **bit-for-bit** on predictions.
- **Final evaluation** (**4,000** balanced examples: **2,000** ham, **2,000** spam): Accuracy **~0.9347**. Ham trades slightly lower precision for very high recall; spam precision is high with more **false negatives** than in the retraining scenario. **True negative:** 1980; **false positive:** 20; **false negative:** 241; **true positive:** 1759.
- **Trust scores:** **Ham** average trust **~0.83** vs **spam** **~0.31**—still higher trust on ham, but spam trust is **higher than** in the repeated-retraining figure, reflecting different data and error patterns.

**Takeaway:** On **unseen** data, accuracy **drops** versus the in-fold-style evaluation in the retraining figure (**~0.97 → ~0.93**), which is expected for generalization testing; **inference remains deterministic** across 10,000 runs.

---

## Comparing the two figures

| Aspect | Retraining (10k trains) | Pre-trained on unseen data (10k inferences) |
|--------|-------------------------|-----------------------------------------------|
| **What varies** | Full retrain each time | Same weights; new/unseen evaluation set |
| **Typical latency** | ~345 ms / iteration (training) | ~44 ms / iteration (inference) |
| **Reported accuracy** | ~0.9746 | ~0.9348 |
| **Prediction consistency** | Identical across all runs | Identical across all runs |

Together, these results support **Trustable** evaluation along two axes: **training stability** under many restarts, and **trust and accuracy on held-out (untrained) data** for a fixed checkpoint.
