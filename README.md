# Scene Change Detection (SCD)

![Python](https://img.shields.io/badge/Python-3.12%2B-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-2.1%2B-ee4c2c)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ed)
![Tests](https://img.shields.io/badge/Tests-Pytest-green)

İki farklı zamana ait sahne görüntüsü ($I^t$, $I^{t'}$) arasındaki yapısal ve anlamsal değişiklikleri tespit eden, yerelleştiren ve sonuçları yorumlayan uçtan uca PyTorch tabanlı Sahne Değişikliği Tespiti (SCD) sistemi.

---

## Teknik Yaklaşım

* **Mimari:** Çift girişli (Siamese) Encoder-Decoder yapısı ile piksel seviyesinde değişiklik maskesi üretimi.
* **Kayıp Fonksiyonu:** Dengesiz sınıf dağılımını (değişen/değişmeyen piksel oranı) yönetmek için `BCEWithLogitsLoss + Dice Loss` kombinasyonu.
* **Anlamlandırma (Post-Processing):** Üretilen ikili değişiklik maskelerinin nesne/kategori tespiti ve alan istatistikleriyle birleştirilerek yorumlanabilir çıktılara dönüştürülmesi.
* **İzleme:** Eğitim/doğrulama kayıpları ve IoU/F1 metrikleri için TensorBoard entegrasyonu.

---

## Sistem Gereksinimleri

* Python >= 3.12
* CUDA destekli GPU (Eğitim için önerilir; inference CPU üzerinde de çalışır)
* Docker (Container ortamında çıkarım için)

## Kurulum

```bash
git clone <repo-url>
cd scene-change-detection
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

---

## Kullanım

### 1. Eğitim (Training)
```bash
python -m src.train --config configs/config.yaml
```
Eğitim metriklerini canlı izlemek için:
```bash
tensorboard --logdir runs/
```

### 2. Çıkarım ve Anlamlandırma (Inference)
Seçilen iki görüntü ($I^t, I^{t'}$) veya video üzerinden değişiklik tespiti ve görselleştirme:
```bash
python -m src.infer \
  --img-t1 samples/t1.jpg \
  --img-t2 samples/t2.jpg \
  --weights checkpoints/best_model.pth \
  --output outputs/result.png
```

---

## Docker ile Çalıştırma

Eğitilmiş model ile ortam bağımsız çıkarım (inference) almak için:

```bash
docker build -t scd-inference -f docker/Dockerfile .
docker run --rm \
  -v $(pwd)/outputs:/app/outputs \
  scd-inference \
  --img-t1 samples/t1.jpg \
  --img-t2 samples/t2.jpg
```

---

## Testler

Veri yükleyici, model tensor boyutları ve çıkarım pipeline'ı için birim testlerini çalıştırın:

```bash
pytest -v tests/
```

---

## Sonuçlar

> *Eğitim tamamlandıktan sonra doğrulama metrikleri (IoU, F1-Score, Precision, Recall) ve örnek görsel/video çıktıları eklenecektir.*