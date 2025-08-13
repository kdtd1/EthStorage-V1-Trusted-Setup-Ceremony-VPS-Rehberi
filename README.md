# EthStorage-V1-Trusted-Setup-Ceremony-VPS-Rehberi
EthStorage V1 Trusted Setup Ceremony — VPS Rehberi


Harika fikir. Aşağıya VPS üzerinde EthStorage V1 Trusted Setup Ceremony’ye katılmak için GitHub README formatında, sade ve pratik bir rehber bıraktım. Dilersen başına-kuyruğuna proje linklerini ekleyip direkt repo’ya koyabilirsin.

⸻

EthStorage V1 Trusted Setup Ceremony — VPS Rehberi

Bu repo, VPS üzerinde EthStorage V1 Trusted Setup Ceremony’ye komut satırından katılmak isteyenler için kısa bir kurulum ve kullanım rehberi içerir.

Gerekenler
	•	Ubuntu/Debian tabanlı bir VPS (root veya sudo yetkisi)
	•	Kararlı internet bağlantısı
	•	GitHub hesabı ve aşağıdaki koşullar:
	•	Hesap en az 1 aylık olmalı
	•	En az 1 public repo
	•	En az 5 hesabı takip ediyor ve en az 1 takipçisi olmalı
	•	CLI’nin Gist okuma/yazma iznini vermen gerekir (attestation bu şekilde yayınlanır)  ￼

Not: CLI yalnızca Linux/macOS üzerinde çalışır.  ￼

Hızlı Kurulum (Ubuntu/Debian)

# 0) Güncelleme ve temel paketler
sudo apt update
sudo apt install -y curl git build-essential screen

# 1) Node.js (NVM ile) — Node 18 LTS önerilir
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
# yeni shell aç veya:
source ~/.bashrc 2>/dev/null || source ~/.profile
nvm install 18
nvm use 18
node -v
npm -v

# 2) Phase2 CLI kur
npm install -g @p0tion/phase2cli
phase2cli -V

CLI paketi: @p0tion/phase2cli.  ￼

VPS’te güvenli çalıştırma (screen)

# log tutarak screen başlat
screen -S ethstorage -L

Ekrandaki screen oturumunda aşağıdakileri çalıştır:

1) GitHub ile yetkilendir

phase2cli auth

Terminalde bir kod görünecek. Başka bir cihazdan https://github.com/login/device adresine girip kodu onayla. Gist izinlerini kabul et.  ￼ ￼

2) Kuyruğa gir ve katkı yap

phase2cli contribute -c ethstorage-v1-trusted-setup-ceremony

	•	“Randomly / Manually” sorusunda Randomly seçebilirsin; Manually seçeceksen uzun ve tekil bir dizi yaz, kaydetme/yeniden kullanma.
	•	CLI seni sıraya alır; sıra gelince hesaplama başlar ve biter.
	•	Katkın tamamlanınca attestation bir Gist olarak yayınlanır (profilinde görebilirsin).  ￼ ￼

Tören penceresi: 13–22 Ağustos 2025 (UTC).  ￼

3) Oturumu arka plana at / geri bağlan
	•	Arka plana al: Ctrl+A, sonra D
	•	Listele: screen -ls
	•	Geri bağlan: screen -r ethstorage
	•	Log dosyası: ~/screenlog.0

4) İş bitince (isteğe bağlı temizlik)

phase2cli clean
phase2cli logout

İzleme ve sağlık kontrolleri

top       # CPU/RAM anlık
free -h   # RAM
df -h     # disk

Sık Karşılaşılan Sorunlar
	•	“You are not qualified”: GitHub koşullarını (hesap yaşı, public repo, 5 follow + 1 follower, Gist izni) kontrol et.  ￼
	•	npm permission (EACCES) hataları: Node’u NVM ile kurduysan sudo kullanma. Gerekirse yeni shell açıp nvm use 18 de.
	•	Network/timeout: Komutu aynı parametreyle tekrar çalıştır; kuyruk yeniden alınır, upload kısmı hariç adımlar baştan olabilir.
	•	Node sürümü uyumsuz: node -v ≥ 18 olduğundan emin ol (NVM ile geçiş yap).
	•	Auth token yok/bozuldu: phase2cli auth ile tekrar giriş yap.

Neden VPS?
	•	7/24 açık ve kopma riski düşük
	•	Hesaplama sırasında yerel makineyi yormaz
	•	screen/tmux ile güvenli yönetim

Kaynaklar
	•	EthStorage duyurusu ve GitHub hesap koşulları.  ￼
	•	Phase2 CLI paketi (npm).  ￼
	•	Tören tarih duyurusu (X/Twitter).  ￼
	•	PSE p0tion (genel konsept/akış).  ￼
	•	CLI’nin Linux/macOS desteği.  ￼

⸻

İstersen bu metni repo’ya README.md olarak koy, üstüne “Katkı yapanlar” bölümü ve kendi attestation Gist’ine link ekle. Düzeltmemi istediğin yer olursa söyle; hızlıca düzenlerim.
