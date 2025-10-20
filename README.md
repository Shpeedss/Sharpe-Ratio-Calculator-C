# Sharpe Oranı Hesaplayıcı (C Programı)

Bu proje, finansal piyasalarda kullanılan önemli bir risk-getiri ölçütü olan **Sharpe oranını** hesaplayan basit bir C programıdır.

## 📊 Sharpe Oranı Nedir?

Sharpe oranı, yatırımın riskine göre ne kadar fazla getiri sağladığını ölçen bir finansal göstergedir.  
Formülü şu şekildedir:

> **Sharpe Oranı = (Yatırım Getirisi – Risksiz Faiz Oranı) / Portföyün Standart Sapması**

Yüksek Sharpe oranı, yatırımın riskine göre daha iyi performans gösterdiğini ifade eder.

| Sharpe Oranı | Yorum |
|---------------|--------|
| < 1 | Düşük – riskine göre zayıf getiri |
| 1 - 2 | İyi – dengeli getiri |
| 2 - 3 | Çok iyi – yüksek performans |
| > 3 | Mükemmel – risk yönetimi başarılı |

---

## 💻 Programın Çalışması

Program, kullanıcıdan üç değer alır:
1. **Yatırım Getirisi (%)**
2. **Risksiz Faiz Oranı (%)**
3. **Portföyün Standart Sapması (%)**

Bu değerleri kullanarak Sharpe oranını hesaplar ve sonucu yorumlar.

---

## 🧠 Kullanım

1. Kod dosyasını `sharpe.c` adıyla kaydedin.  
2. Terminal veya komut satırında şu komutu girin:

```bash
gcc sharpe.c -o sharpe
