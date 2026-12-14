# OmniMol_FoundationToxNet: Çok Modlu Derin Öğrenme ve Stacking ile In-Silico Çoklu Toksisite Tahmini

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1z5_tW9vDKKZk_PGx6c65ni1dvP69ZxOS?usp=sharing)

**Makine ve Derin Öğrenme Uygulamaları Eğitimi** kapsamında geliştirilen bu proje; ilaç adayı moleküllerin **NIH Tox21** veri setindeki **12 farklı nükleer reseptör ve hücresel stres yolağı** üzerindeki toksik etkilerini laboratuvar sentezi öncesinde (*in-silico*) tahmin eden uçtan uca bir yapay zeka sistemidir.

---

## 1. Problem Tanımı ve Amaç
Yeni ilaç adaylarının klinik öncesi ve klinik aşamalarda başarısız olmasının temel nedenlerinden biri öngörülemeyen hücresel ve organ düzeyindeki toksisitedir. Bu çalışmada moleküllerin kimyasal yapıları (SMILES dizilimleri, 2D moleküler grafikler ve atom-bağ topolojileri) kullanılarak 12 farklı biyolojik hedef üzerindeki toksisite olasılıkları tahmin edilmekte ve yüksek riskli bileşiklerin erken aşamada elenmesi amaçlanmaktadır.

---

## 2. Veri Seti
* **Kaynak:** [NIH Tox21 (MoleculeNet / DeepChem)](https://deepchemdata.s3-us-west-1.amazonaws.com/datasets/tox21.csv.gz)
* **Kapsam:** 7.831 kimyasal bileşik ve 12 biyolojik hedef (`NR-AR`, `NR-AR-LBD`, `NR-AhR`, `NR-Aromatase`, `NR-ER`, `NR-ER-LBD`, `NR-PPAR-gamma`, `SR-ARE`, `SR-ATAD5`, `SR-HSE`, `SR-MMP`, `SR-p53`).
* **Veri Zorlukları:** Yüksek sınıf dengesizliği (%3–%15 pozitif oran) ve tüm bileşiklerin her deney panelinde ölçülmemesinden kaynaklanan eksik değerler (`NaN`).

---

## 3. Model Mimarisi (`OmniMol_FoundationToxNet`)
Sistem, 4 farklı moleküler veri temsilini işleyen hibrit derin öğrenme mimarisi ile gradyan artırmalı ağaç modellerini (**XGBoost, LightGBM, CatBoost**) **5-Katlı Çapraz Doğrulama (5-Fold Multilabel Stratified CV)** ve **Out-of-Fold Stacking Meta-Learner** yapısında birleştirir:

* **Kol 1 (Moleküler Graf Ağı):** Atom düğüm özellikleri (`64×9`) ve kimyasal bağ tensörlerini (`64×64×4`) mesajlaşma mekanizmasıyla işleyen özel **Edge-Conditioned Graph Attention Layer (GATv2)**.
* **Kol 2 (SMILES Transformer):** Karakter seviyesinde tokenize edilmiş kimyasal dizilimleri işleyen **1D-Conv + Multi-Head Self-Attention** bloğu.
* **Kol 3 (2D Moleküler Görüntü):** RDKit ile üretilen `96×96×3` moleküler iskelet grafiklerini işleyen **Squeeze-and-Excitation (SE) 2D-CNN**.
* **Kol 4 (Biyokimyasal Vektör):** 2048-bit Morgan (ECFP4) + 167-bit MACCS parmak izi ve 12 fizikokimyasal tanımlayıcıdan (`2.227` boyut) oluşan **MLP** bloğu.
* **Özel Kayıp Fonksiyonu ve Eğitim:** Eksik deney ölçümlerini (`NaN`) maskeleyen ve nadir sınıfları ağırlıklandıran **Weighted Focal Masked Binary Cross-Entropy Loss**, 12 epoch **Self-Supervised Auxiliary Pretraining**, **Optuna** hiperparametre optimizasyonu ve **Monte Carlo Dropout** belirsizlik tahmini.

---

## 4. Bağımsız Test Seti Değerlendirme Sonuçları

| Hedef Yolak | XGB AUC | CatBoost AUC | OmniMol DL AUC | Stacking AUC | Stacking PR-AUC | Opt. F1 | MCC |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **NR-AR** | 0.7797 | 0.7967 | 0.7537 | 0.7612 | 0.5299 | 0.5484 | 0.5846 |
| **NR-AR-LBD** | 0.7876 | 0.7830 | 0.7625 | 0.7635 | 0.5387 | 0.6038 | 0.6129 |
| **NR-AhR** | 0.9170 | 0.9140 | 0.8976 | 0.9128 | 0.7469 | 0.6701 | 0.6346 |
| **NR-Aromatase** | 0.9044 | 0.9118 | 0.8894 | 0.9088 | 0.5591 | 0.4762 | 0.4809 |
| **NR-ER** | 0.7649 | 0.7450 | 0.7331 | 0.7569 | 0.5176 | 0.4757 | 0.4272 |
| **NR-ER-LBD** | 0.8520 | 0.8164 | 0.8400 | 0.8470 | 0.5357 | 0.5000 | 0.5003 |
| **NR-PPAR-gamma** | 0.8632 | 0.8608 | 0.8638 | 0.8753 | 0.4172 | 0.4118 | 0.4785 |
| **SR-ARE** | 0.8534 | 0.8290 | 0.8317 | 0.8604 | 0.6371 | 0.5977 | 0.5197 |
| **SR-ATAD5** | 0.8521 | 0.8465 | 0.8272 | 0.8488 | 0.3637 | 0.3704 | 0.3841 |
| **SR-HSE** | 0.7754 | 0.7717 | 0.7716 | 0.7878 | 0.3476 | 0.2564 | 0.2447 |
| **SR-MMP** | 0.9324 | 0.9237 | 0.9196 | **0.9367** | **0.8123** | **0.7623** | **0.7217** |
| **SR-p53** | 0.8423 | 0.8154 | 0.8113 | 0.8351 | 0.3950 | 0.3636 | 0.3526 |
| **GENEL ORTALAMA** | **0.8437** | **0.8345** | **0.8251** | **0.8412** | **0.5334** | **0.5030** | **0.4952** |

---

## 5. Depo Yapısı
* `notebooks/`: Uçtan uca Google Colab uygulama kodu (`.ipynb`)
* `figures/`: EDA, model karşılaştırma, Confusion Matrix ve SHAP/Hata analizi görselleri
* `report/`: Final proje raporu (`.docx`)
* `requirements.txt`: Gerekli Python kütüphaneleri
