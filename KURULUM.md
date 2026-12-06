# 6338 deposunu Claude Code ile kur

Bu sayfa terminal erişimi olan **Claude Code** içindir. Normal Claude sohbetinde bağlantıyı açmak bilgisayarına kurulum yapmaz. Kurulum alıcının kendi bilgisayarında veya açık Claude Code çalışma ortamında yapılır; hesaplar, anahtarlar ve mevcut Codex ayarları taşınmaz.

## Claude Code'a verilecek komut

Aşağıdaki metni Claude Code'a yapıştır. Kurulum izinleri çıkarsa onaylamadan önce komutu incele.

```text
https://github.com/oralkaan12345-source/6338 depomu yeni bir 6338 klasörüne klonla. KURULUM.md dosyasını oku. İşletim sistemimi ve önkoşulları kontrol et; Claude Code için belgelenmiş dört temel skilli (caveman, find-skills, impeccable, ponytail), Creator Stack'i, LangGraph'i, RTK'yı, Vercel Skills CLI'ı, FFmpeg'i ve uyumluysa MoneyPrinterTurbo'yu kur. Önce proje kapsamını kullan, mevcut kurulumların üzerine yazma. Graphify entegrasyonu ve REA için ayrı onay iste; onay olmadan ilgili kurulum komutlarını çalıştırma. Kurulumları güvenli örneklerle doğrula ve hangilerinin çalıştığını, hangilerinin eksik kaldığını yaz. Hesap bağlama, video yükleme, GitHub'a değişiklik yollama veya izinleri gevşetme.
```

## 1. Depoyu aç ve önkoşulları kontrol et

```bash
git clone https://github.com/oralkaan12345-source/6338.git
cd 6338
```

- [Git](https://git-scm.com/downloads), [Node.js 22.20+](https://nodejs.org/), [uv](https://docs.astral.sh/uv/getting-started/installation/), Creator Stack için Python 3.11–3.13 (aşağıda 3.13) ve [FFmpeg/ffprobe](https://ffmpeg.org/download.html).
- **Windows:** Skill'leri Claude Code'u çalıştırdığın ortamda kur. Claude Code Windows'ta çalışıyorsa yerel skill'ler Windows'a kurulur. MoneyPrinterTurbo için ayrı bir Linux/WSL terminali kullan; WSL'de aynı depoyu yeniden klonlayabilir veya erişilebilen kopyayı açabilirsin. Windows'taki bir skill WSL'ye otomatik taşınmaz.
- Sistem genelinde kurulum, mevcut skill değişikliği, yeni hook veya MCP sunucusu gerekiyorsa önce yerel kullanıcıya neyin değişeceğini göster. Çalışan mevcut kurulumu koru. Ayrı hesap bağlama gerekmez.

## 2. Claude Code skill'lerini kur

Aşağıdaki ilk üç komut, varsayılan olarak yalnızca açık projeyi hedefler. Tüm projelere kurmak için kullanıcı isterse `-g` eklenebilir.

```bash
npx skills@1.9.0 add JuliusBrussee/caveman --skill caveman -a claude-code
npx skills@1.9.0 add vercel-labs/skills --skill find-skills -a claude-code
npx skills@1.9.0 add DietrichGebert/ponytail --skill ponytail -a claude-code
```

**Impeccable:** `npx impeccable install --no-hooks` çalıştır ve menüden **Claude Code** ile **proje kapsamını** seç. [Üreticinin kurulum rehberi](https://impeccable.style/tutorials/getting-started/).

**Graphify (isteğe bağlı):** Standart Claude Code kurulumu proje talimatlarını günceller ve `.claude/settings.json` dosyasına otomatik çalışan hook'lar yazar. Yalnızca alıcı bu değişiklikleri önceden açıkça onaylarsa [Graphify adımlarını](CLAUDE-SKILLS.md#graphify-ayrı-onayla) uygula.

## 3. Creator Stack, LangGraph, RTK ve Skills CLI

Komutları klonun kökünden çalıştır:

```bash
uv sync --locked --project creator-stack/agents --python 3.13
uv run --locked --project creator-stack/agents --python 3.13 python creator-stack/agents/pipeline.py --brief creator-stack/agents/examples/ay-evreleri.json
npm ci --prefix skills --ignore-scripts --no-audit --no-fund
npm --prefix skills run find -- pdf
ffmpeg -version
ffprobe -version
```

Creator Stack'i Claude Code'da kullanmak için `creator-stack/skills/creator-stack/SKILL.md` dosyasını bu klonun `.claude/skills/creator-stack/SKILL.md` konumuna kopyala; hedef zaten varsa üzerine yazma. Claude Code'u klonun kökünde yeniden açıp `/creator-stack` komutuyla çağır. **`install-codex-skill.ps1` Claude Code için kullanılmaz.** [Claude Code skill kapsamları](https://code.claude.com/docs/en/skills).

- **RTK, Windows x64 / PowerShell:** `.\creator-stack\token\install-windows.ps1`
- **RTK, Linux x86_64 veya x86_64 WSL:** `bash creator-stack/token/install-linux.sh`
- **Diğer sistemler:** Bu deponun sabit sürümlü RTK betikleri bunları hedeflemez. [RTK 1.2.1 resmî indirmelerinde](https://github.com/rtk-ai/rtk/releases/tag/v1.2.1) uyumlu paket olup olmadığına bak.
- [Creator Stack kullanım rehberi](creator-stack/README.md). Akış yerel taslak üretir; YouTube hesabı bağlamaz ve yayın yapmaz.

## 4. MoneyPrinterTurbo ve video testi

Linux/WSL terminalinde klonun kökünden:

```bash
bash video/setup.sh
bash video/smoke-test.sh /tmp/6338-video-smoke.mp4
```

İlk komut sabitlenmiş MoneyPrinterTurbo sürümünü kurar. İkinci komut ayrı bir FFmpeg örnek testi yapar; tek başına MoneyPrinterTurbo ile video üretildiğini kanıtlamaz. MoneyPrinterTurbo örnek üretim ve sürüm kontrolü için [video rehberini](video/README.md) izle. Gerekli ortam yoksa bu adımı kurulmuş sayma.

## 5. REA ve son kontrol

REA burada kurulum kaydı olarak yer alır, diğer araçlar için gerekmez. Kullanıcı özellikle onaylarsa [REA'nın resmî kurulum sayfasından](https://rea.tools/get-started/) Claude Code'u seç. MCP kaydını ve canlı bağlantıyı ayrı ayrı doğrula; yalnızca yükleyicinin bitmesini bağlantının çalıştığı sanma.

Claude Code'u yeniden aç. Projede `/caveman`, `/find-skills`, `/ponytail`, `/impeccable` ve `/creator-stack` komutlarının göründüğünü kontrol et. Graphify ayrıca kurulduysa `/graphify` komutunu da kontrol et. Sonuçta **kuruldu**, **test edildi** ve **eksik** durumlarını ayrı yaz. Bu rehber kurulum yolunu belgeler; alıcının bilgisayarında test yapıldığı anlamına gelmez.
