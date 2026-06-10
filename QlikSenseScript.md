# Qlik Sense Script - Mağaza Devir (Store Transfer) İşlemleri Stok Ortalaması Düzeltmesi

Bu script; `MBEW` tablosundaki mağaza stok verilerini işlerken, devredilen/kodu değişen mağazaların ilk açılış ayında önceki ay stok verilerinin (`PrevSALK3` ve `PrevLBKUM`) `0` gelmesi durumunu düzeltir.
Eski mağazanın kapanış ayındaki `SALK3` ve `LBKUM` değerlerini alarak, yeni mağazanın açılış ayında `PrevSALK3` ve `PrevLBKUM` olarak atar. Ardından doğru ortalamaları hesaplayarak `AVG_SALK3` ve `AVG_LBKUM` alanlarını oluşturur.

```qlik
// 1. Yeni Mağaza ve Eski Mağaza eşleştirmesini (ZR032_MAP) ve Mağaza Açılış Tarihini (WRF1) yükleyelim.
Transfer_Info:
LOAD
    ZR032.TWERKS as NewStore,
    ZR032.SWERKS as OldStore
FROM [lib://Source/ZR032_MAP.qvd] (qvd); // Kendi veri kaynağınıza göre güncelleyin

Left Join (Transfer_Info)
LOAD
    WRF1.WERKS as NewStore,
    // Açılış tarihini YYYYMM formatına çeviriyoruz. Örn: 15.08.2023 -> 202308
    Text(Date(Date#(WRF1.OpenDate, 'DD.MM.YYYY'), 'YYYYMM')) as OpenMonth_YYYYMM,
    // Açılış tarihinden bir ay öncesini bulup YYYYMM formatına çeviriyoruz. Örn: 15.08.2023 -> 202307
    Text(Date(AddMonths(Date#(WRF1.OpenDate, 'DD.MM.YYYY'), -1), 'YYYYMM')) as PrevMonth_YYYYMM
FROM [lib://Source/WRF1.qvd] (qvd); // Kendi veri kaynağınıza göre güncelleyin


// 2. Ana MBEW verimizi geçici bir tabloya yükleyelim.
// (Eğer halihazırda yüklüyse Resident ile alabilirsiniz, veya SQL/QVD'den çekebilirsiniz)
Temp_MBEW:
LOAD
     MBEW.MATNR,
     MBEW.BWKEY,
     MBEW.MATKL,
     MBEW.Partial_Key,
     MBEW.Key,
     MBEW.LBKUM,
     MBEW.SALK3,
     MBEW.PrevLBKUM,
     MBEW.PrevSALK3,
     MBEW.Tuket_Adet,
     MBEW.Tuket_Tutar,
     Text(MBEW.SPMON) as MBEW.SPMON
FROM [lib://Source/MBEW.qvd] (qvd); // Kendi veri kaynağınıza göre güncelleyin


// 3. Eski mağazanın önceki aya (PrevMonth_YYYYMM) ait kapanış verilerini (SALK3 ve LBKUM) bulalım.
Old_Store_Values:
LOAD
    MBEW.BWKEY as OldStore,
    MBEW.SPMON as PrevMonth_YYYYMM,
    MBEW.MATNR,
    MBEW.SALK3 as Old_SALK3,
    MBEW.LBKUM as Old_LBKUM
Resident Temp_MBEW;

// Eski mağaza kapanış verilerini Transfer_Info ile birleştirerek Yeni Mağaza Koduna ve Yeni Mağaza Açılış Ayına (OpenMonth_YYYYMM) taşıyalım.
Inner Join (Old_Store_Values)
LOAD
    OldStore,
    NewStore,
    PrevMonth_YYYYMM,
    OpenMonth_YYYYMM
Resident Transfer_Info;


// 4. Yeni Mağaza Kodu + Açılış Ayı + Malzeme Kodu üçlüsü için önceki ay stok tutar (SALK3) ve miktar (LBKUM) mapping tablolarını oluşturalım.
Map_Old_SALK3:
Mapping LOAD
    NewStore & '|' & OpenMonth_YYYYMM & '|' & MBEW.MATNR as Key,
    Old_SALK3
Resident Old_Store_Values;

Map_Old_LBKUM:
Mapping LOAD
    NewStore & '|' & OpenMonth_YYYYMM & '|' & MBEW.MATNR as Key,
    Old_LBKUM
Resident Old_Store_Values;

// Mapping işlemi tamamlandığı için gereksiz tabloları hafızadan silelim.
Drop Table Old_Store_Values;
Drop Table Transfer_Info;


// 5. Ana tablomuzda ApplyMap ile yeni değerleri basalım ve yeni bir ara tablo oluşturalım.
Final_MBEW:
LOAD
     MBEW.MATNR,
     MBEW.BWKEY,
     MBEW.MATKL,
     MBEW.Partial_Key,
     MBEW.Key,
     MBEW.LBKUM,
     MBEW.SALK3,
     MBEW.Tuket_Adet,
     MBEW.Tuket_Tutar,
     MBEW.SPMON,

     // Eğer Map'te bu mağaza-ay-malzeme eşleşmesi varsa (yeni mağaza açılışı) eski değeri al, yoksa mevcut PrevSALK3'ü kullan
     If(ApplyMap('Map_Old_SALK3', MBEW.BWKEY & '|' & MBEW.SPMON & '|' & MBEW.MATNR, 'N/A') = 'N/A',
        MBEW.PrevSALK3,
        ApplyMap('Map_Old_SALK3', MBEW.BWKEY & '|' & MBEW.SPMON & '|' & MBEW.MATNR, 'N/A')
     ) as MBEW.PrevSALK3_Corrected,

     // Eğer Map'te eşleşme varsa eski değeri al, yoksa mevcut PrevLBKUM'u kullan
     If(ApplyMap('Map_Old_LBKUM', MBEW.BWKEY & '|' & MBEW.SPMON & '|' & MBEW.MATNR, 'N/A') = 'N/A',
        MBEW.PrevLBKUM,
        ApplyMap('Map_Old_LBKUM', MBEW.BWKEY & '|' & MBEW.SPMON & '|' & MBEW.MATNR, 'N/A')
     ) as MBEW.PrevLBKUM_Corrected
Resident Temp_MBEW;

Drop Table Temp_MBEW;

// 6. Ortalamaları hesaplayıp son MBEW tablomuzu oluşturalım.
MBEW:
LOAD
     MBEW.MATNR,
     MBEW.BWKEY,
     MBEW.MATKL,
     MBEW.Partial_Key,
     MBEW.Key,
     MBEW.LBKUM,
     MBEW.SALK3,
     MBEW.Tuket_Adet,
     MBEW.Tuket_Tutar,
     MBEW.SPMON,

     // Düzeltilmiş önceki ay değerlerini kalıcı isimleriyle alıyoruz.
     MBEW.PrevSALK3_Corrected as MBEW.PrevSALK3,
     MBEW.PrevLBKUM_Corrected as MBEW.PrevLBKUM,

     // Güncel ve düzeltilmiş önceki dönem değerlerinin ortalaması
     (MBEW.SALK3 + MBEW.PrevSALK3_Corrected) / 2 as MBEW.AVG_SALK3,
     (MBEW.LBKUM + MBEW.PrevLBKUM_Corrected) / 2 as MBEW.AVG_LBKUM
Resident Final_MBEW;

Drop Table Final_MBEW;
```
