# Arama Takip — Windows dağıtımı

Bu depo Arama Takip uygulamasının kurulum ve güncelleme dosyalarını dağıtır. Kaynak kodu, müşteri kayıtları, kullanıcı parolaları ve özel imzalama anahtarları bu depoya yüklenmez.

[Son sürümü ve kurulum dosyasını aç](https://github.com/murselytm/arama-takip-guncellemeler/releases/latest)

## Kurulum

Windows 10 22H2 veya Windows 11, 64 bit gerekir. Kurulum gerekli .NET bileşenlerini içerir ve mevcut Windows kullanıcısına yapılır. Programı size verilen uygulama hesabıyla açın. İndirme bağlantısının açık olması müşteri verilerine erişim sağlamaz.

## Güncellemeler

0.1.0 ilk deneme sürümünde otomatik güncelleme yoktur; ilk geçiş yeni kurulum dosyasıyla yapılır. Güncelleme destekli sürümler açılışta ve program açıkken altı saatte bir yeni sürüm arar, uygun paketi indirir ve yayıncı imzasıyla SHA-256 özetini doğrular.

Doğrulanmış paket programdan tam çıkışta kurulur. Güncellemeler ekranındaki yeniden başlatma seçeneği mevcut kaydetme akışını kullanır. Program açık çalışmaları zorla kapatmaz. Ayarlar ve günlük yedekler korunur.

Sürüm varlıkları kurulum EXE’si, SHA-256 dosyası ve imzalı update.json bildirimidir. Güncelleme imzası programdaki yayıncı açık anahtarıyla doğrulanır. Bu imza Windows yayıncı sertifikasından ayrıdır; ilk dağıtımlar henüz Windows kod imzalama sertifikası taşımaz.
