EthStorage V1 Trusted Setup — VPS Üzerinden Katılım Rehberi

Bu rehber, VPS üzerinde EthStorage V1 Trusted Setup Ceremony’ye katılımı anlatıyor.

[!GEREKSİNİMLER]
	•    Ubuntu 22.04 ya da 24.04 tabanlı bir VPS, 4–8 GB RAM önerilir.
	•	1 aydan daha uzun zaman önce açılmış, 1 adet public repo açılmış, 5 hesabı takip eden ve en az 1 hesap tarafından takip edilen bir GitHub hesabı.



Hızlı Başlangıç (Ubuntu)

1) Sistem güncelle ve temel araçları kur

         sudo apt update
         sudo apt install -y curl git build-essential screen

2) Node.js 18 LTS (NVM ile)

# NVM kur
         curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash

# Shell'i güncelle (yeni oturum açabilir veya aşağıdakini çalıştırabilirsin)
         source ~/.bashrc 2>/dev/null || source ~/.profile

# Node 18 yükle ve kullan
           nvm install 18
           nvm use 18

# Kontrol
          node -v
           npm -v

3) Phase2 CLI’yi yükle

           npm install -g @p0tion/phase2cli
           phase2cli -V


⸻

VPS’te Güvenli Çalıştırma (screen ile)

         sudo apt install screen
çıkan soruya Y basıyoruz.

4) screen başlat (log’lu)

          screen -S ethstorage -L

5) GitHub ile yetkilendir (tek seferlik)

          phase2cli auth

	•	Terminalde bir kod çıkar; başka bir cihazdan https://github.com/login/device adresine girip kodu onayla.
	•	Gist iznini kabul et. “Authenticated as @kullanici” yazısını görürsün.

6) Katkı kuyruğuna gir

          phase2cli contribute -c ethstorage-v1-trusted-setup-ceremony

	•	“Entropy” sorusunda Randomly seçebilir ya da Manually uzun ve benzersiz bir dizi yazabilirsin. (Bu diziyi asla ve asla kaydetme/yeniden kullanma.)
	•	Ekranda “Waiting Queue” sayacı görünür. Sıran gelince otomatik hesaplamaya başlar, biter ve yükleme yapılır.

[!ÖNEMLİ]
Katkı beklerken oturumu arka plana almak için:
	•	Detach: Ctrl + A, sonra D
	•	Geri dön: screen -r ethstorage
	•	Açık oturumları listele: screen -ls
	•	Log dosyası: ~/screenlog.0

⸻

İzleme / Kaynak Kontrolü

Ayrı bir oturumda durumu gözlemlemek için:

top       # CPU/RAM
free -h   # RAM
df -h     # Disk alanı


⸻

İş Bitince (İsteğe bağlı temizlik)

        phase2cli clean
        phase2cli logout


⸻

Sık Karşılaşılan Durumlar

[!NOTE]
Kuyruk çok uzun: Normal. screen ile detache edip bırakabilirsin; VPS açık kaldığı sürece sorun olmaz.

[!WARNING]
Bağlantı/timeout: Komutu aynı parametrelerle tekrar çalıştır.
Hesaplama adımını yarıda kesersen o adımı baştan yapman gerekebilir (upload hariç).

[!IMPORTANT]
npm izin hataları (EACCES): Node’u NVM ile kurduysan sudo kullanma; yeni shell açıp nvm use 18 de.

[!TIP]
Aynı makinede başka işler: CPU/RAM yoğun olabilir; mümkünse katkı sırasında ağır iş çalıştırma.

⸻

SSS

Bu neyin töreni?
zk-SNARK (Groth16) Phase 2 töreni. Her katılımcı rastgelelik ekler; en az bir kişinin katkısı dürüstse parametreler güvenlidir.

GitHub neden gerekiyor?
CLI, attestation’ı Gist olarak yayınlar; bunun için GitHub OAuth (device flow) ile giriş yapılır.

VPS yerine kendi bilgisayarımda olur mu?
Olur. Ancak bekleme+hesaplama sırasında kapanma/uyku olmasın. VPS bu yüzden tercih ediliyor. MacOS kullanıp ORBSTACK ile içine Ubuntu kurup aynı adımları takip ederek yapabilirsinz. İnternet kopmaması ve bilgisayarınzıın uyku moduna girmemesi önemli.



Hızlı Kontrol Listesi
	•	Ubuntu/Debian VPS’e bağlandım
	•	curl git build-essential screen kuruldu
	•	Node 18 (NVM) kuruldu ve aktif (node -v OK)
	•	@p0tion/phase2cli kuruldu (phase2cli -V OK)
	•	phase2cli auth ile GitHub yetkilendirildi
	•	phase2cli contribute -c ethstorage-v1-trusted-setup-ceremony çalışıyor
	•	screen detache/reattach komutları biliyorum (Ctrl+A D, screen -r)



