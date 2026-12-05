# 6338 Toolkit

**[Claude Code skill’lerini kur veya paylaş →](CLAUDE-SKILLS.md)** · [Tüm GitHub skill envanteri](SKILL-ENVANTERI.md) · [Tam araç kurulumu](KURULUM.md)

Bu depoyu birine gönderiyorsan, kurulum sayfasındaki hazır metni Claude Code’a yapıştırabilir. Sayfa depoyu klonlamayı, Claude Code skill’lerini ve diğer araçların kurulumunu kapsar.

Bu depo GitHub kaynaklı araçların kurulum dosyalarını ve sürüm kayıtlarını içerir. Üçüncü taraf kaynak kodunu veya kurulu program dosyalarını kopyalamaz. Depoyu indirmek araçları otomatik kurmaz.

## GitHub kurulum envanteri

| Araç ve kaynak | Doğrulanan durum | Bu depodaki dosyalar |
| --- | --- | --- |
| [MoneyPrinterTurbo 1.3.11](https://github.com/harry0703/MoneyPrinterTurbo) | Bulutta kuruldu ve MP4 üretimi test edildi. | [Video kurulumu](video/README.md) |
| [Vercel Skills CLI 1.9.0](https://github.com/vercel-labs/skills/releases/tag/v1.9.0) | Bulutta kuruldu ve arama test edildi. Arama sonuçlarından bir skill kurulmadı. | [Paket ve sürüm](skills/package.json) |
| [LangGraph 1.2.24](https://github.com/langchain-ai/langgraph) | Windows Creator Stack içinde çoklu ajan akışı test edildi. | [Creator Stack kurulumu](creator-stack/README.md) ve [sabit bağımlılık](creator-stack/agents/pyproject.toml) |
| [RTK 1.2.1](https://github.com/rtk-ai/rtk/releases/tag/v1.2.1) | Windows Creator Stack içinde terminal çıktısı için test edildi. | [RTK kurulumu](creator-stack/token/README.md) |

**Ayrı kurulum kaydı:** [REA 6.8.0](https://github.com/morluto/rea) Windows Codex’e kayıtlı olarak doğrulandı. Canlı bağlantısı test edilmedi. Burada yalnızca kaynak ve durum kaydı var.

Bu listede ChatGPT eklentileri, hesap bağlantıları veya erişim anahtarları yoktur. Bu depo YouTube’a yükleme veya otomatik yayın yapmaz.

### Genel kullanım için son eklenen 5 skill

Bu beş skill'in Windows Codex'te kurulu olduğu 5 Aralık 2026'da doğrulandı. Bağlantılar özgün GitHub kaynaklarını gösterir; yerel dosyalar veya kullanıcı ayarları bu depoya kopyalanmadı.

| Skill | GitHub kaynağı | Ne yapar? |
| --- | --- | --- |
| `caveman` | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman/tree/main/skills/caveman) | Teknik bilgiyi koruyarak daha kısa yanıtlar verir. |
| `find-skills` | [vercel-labs/skills](https://github.com/vercel-labs/skills/tree/main/skills/find-skills) | İhtiyaca göre skill bulur. Yukarıdaki Skills CLI ile aynı depodan gelir ama ayrı bir skill'dir. |
| `graphify` | [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Bir projenin dosyaları ve kodu arasındaki ilişkileri haritalar. Yerel sürüm kaydı: `0.9.126`. |
| `impeccable` | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | Arayüz tasarımı ve kullanıcı deneyimi için inceleme ve düzenleme rehberi sağlar. |
| `ponytail` | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail/tree/main/skills/ponytail) | Gereksiz kod ve bağımlılık eklemeden çalışan en basit çözümü hedefler. |

## 1. Video üretimi

[MoneyPrinterTurbo 1.3.11](https://github.com/harry0703/MoneyPrinterTurbo), 9:16 MP4 hazırlamak için seçildi. Hazır görselleri, ses ve altyazıyı birleştirir; kendi başına yeni fotogerçekçi sahne üretmekle aynı şey değildir. Kurulum, sabit kaynak sürümü ve örnek komutlar: [video/README.md](video/README.md).

```bash
bash video/setup.sh
bash video/smoke-test.sh /tmp/video-smoke.mp4
```

FFmpeg testi, MoneyPrinterTurbo kurulmadan da çalışır. Bulut testi: 1080×1920, H.264/AAC, İngilizce örnek ses ve gömülü altyazı. MoneyPrinterTurbo ayrıca bulutta kuruldu ve yerel görsel ile WAV kaydından bir 1080×1920 H.264/AAC MP4 üretti. Bu deneme bir YouTube hesabı bağlamadı ve hiçbir şey yayımlamadı.

Kendi görsellerin ve ses dosyanla çevrimdışı üretim için:

```bash
python3 video/render.py --audio narration.wav --output preview.mp4 first.jpg second.jpg third.jpg
```

## 2. Skill bulma

[Vercel Skills 1.9.0](https://github.com/vercel-labs/skills/releases/tag/v1.9.0) farklı üreticilerin skill'lerini konuya göre bulur. [OpenAI Skills](https://github.com/openai/skills) resmî Codex seçeneklerini kontrol etmek için ilk kaynak. Node.js 22.20.0+ gerekir.

```bash
cd skills
npm ci --ignore-scripts --no-audit --no-fund
DO_NOT_TRACK=1 npm run find -- pdf
```

`pdf` araması gerçek sonuçlarla test edildi. Arama terimi skills.sh hizmetine gider. Arama hiçbir skill kurmaz. Bir sonuç kullanılmadan önce deposunu, lisansını, SKILL.md dosyasını ve varsa betiklerini incele. Kurulum dizinini ve kapsamını kurmadan önce seç.
