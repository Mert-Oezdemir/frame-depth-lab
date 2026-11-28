# Deterministik 3B video sahnesi — deney notu

Tarih: 2026-11-28 · Durum: öneri, uygulanmadı.

Mevcut Frame Depth Lab, kendi Canvas projeksiyonuyla çalışan bağımsız 3B sahnedir; Three.js kullanıldığı iddia edilmemeli. Bu küçük proje, video motoruna 3B sahne aktarımının ölçülebileceği bir deney alanı olabilir.

- P0: mevcut kamera, yörünge, wireframe ve PNG export davranışını test et. Aynı zaman değeriyle aynı sahne durumunu veren setFrame(frame, fps) benzeri arayüz tasarla; mevcut oynatma/scrub özelliğini koru.
- P1: kamera konumu, hedef, easing, geometri ve renkler için küçük sürümlü JSON sahne reçetesi. Aynı örneği ayrı, isteğe bağlı bir Three.js adaptörüyle karşılaştır; bağımsız Canvas sürümü varsayılan ve offline kalsın. Kinetic Signal Studio Bézier eğrileri yalnızca veri olarak aktarılabilir.
- P1: 3 saniye / 30 fps kare dizisi; dosya isimleri sıralı, boyutlar sabit. Tarayıcıda font/asset hazırlığı, hata ve WebGL kaybı kontrolü. Gerekirse [Video Edit Workbench](https://github.com/Mert-Oezdemir/video-edit-workbench) ile MP4'e dönüştürme deneyi; burada yeni tam kurgu motoru geliştirme.
- P2: 3B parça açıklaması veya bilimsel olmayan örnek uzay sahnesi gibi anlatım şablonları. Yanlış bilimsel doğruluk iddiası yok.

## Kabul

- [ ] Mevcut offline Canvas demo bağımlılıksız çalışır.
- [ ] Seçilen kareler scrub ve dışa aktarımda aynı durumu gösterir.
- [ ] Canvas ve Three.js karşılaştırması aynı cihaz, sahne, FPS, çözünürlük ve kalite hedefiyle ölçülür.
- [ ] 90 kare tamamlanır; eksik kare veya WebGL hatası açıkça raporlanır.
- [ ] Kullanılan yeni paketler, varlıklar ve lisanslar kaydedilir; otomatik ağ çağrısı yok.

Önce küçük deney; başarılı olursa ana motorun sahne sözleşmesine uyumlu bir adaptör düşün.
