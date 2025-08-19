Titanic Survival Prediction

Bu proje, Titanic veri seti üzerinde yolcuların hayatta kalıp kalmayacağını tahmin etmeye yöneliktir. Kullanılan yöntemler arasında veri temizleme, özellik mühendisliği ve makine öğrenmesi modelleri yer almaktadır.

Gereksinimler

Python 3.x

pandas

scikit-learn

seaborn

matplotlib

Veri Seti

Kaynak: Seaborn kütüphanesi (sns.load_dataset('titanic'))

Öznitelikler: pclass, sex, age, sibsp, parch, fare, embark_town, class, who, adult_male, deck, embarked, alone, survived

Hedef değişken: survived (0 = Hayatta kalamadı, 1 = Hayatta kaldı)

Veri Ön İşleme

Gereksiz sütunlar düşürüldü: deck, embarked, alive, who, adult_male.

Eksik değerler dolduruldu:

age sütunundaki eksik değerler medyan ile dolduruldu.

embark_town sütunundaki eksik değerler mod ile dolduruldu.

Kategorik değişkenler one-hot encoding ile sayısal hale getirildi.

Model Eğitimi

Kullanılan model: RandomForestClassifier

Eğitim ve test verisi olarak verinin %80’i eğitim, %20’si test için ayrıldı.

Pipeline ile veri ön işleme ve model birleştirildi.

Sonuçlar

Accuracy: 0.81

Confusion Matrix:

[[90 15]
 [19 55]]


Classification Report:

              precision    recall  f1-score   support

         0       0.83      0.86      0.84       105
         1       0.79      0.74      0.76        74

  accuracy                           0.81       179
 macro avg       0.81      0.80      0.80       179


weighted avg 0.81 0.81 0.81 179


## Hatalar ve Çözümler
- `SettingWithCopyWarning` uyarısı: Pandas 3.0 ile inplace parametresi değişeceği için `df[col] = df[col].method()` şeklinde güncellendi.
- `KeyError: 'who'`: Pipeline’daki categorical_features listesinde veride bulunmayan bir sütun vardı; bu sütun listeden çıkarıldı
