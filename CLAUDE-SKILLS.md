# Claude Code için 6338 skill seçkisi

**Paylaşılacak sayfa bu.** Burada yalnızca Claude Code için kurulum yolu olan skill'ler var. Tarayıcıda linki açmak kendiliğinden kurulum yapmaz. Claude Code'da, skill'leri kullanacağın proje açıkken aşağıdaki metni yapıştır.

```text
https://github.com/oralkaan12345-source/6338/blob/main/CLAUDE-SKILLS.md sayfasındaki Genel kullanım bölümünde bulunan 4 skilli bu Claude Code projesine kur: caveman, find-skills, impeccable ve ponytail. Graphify entegrasyonunu veya CLI'ını otomatik kurma; ayrı onayım olmadan Graphify kurulum komutlarını çalıştırma. Resmî kaynak ve komutları kontrol et. Önce eksik önkoşulları ve yapılacak değişiklikleri göster. Var olan dosyaların üzerine yazma. İsteğe bağlı paketleri, hesap bağlantılarını, MCP sunucularını ve hook'ları açık onayım olmadan etkinleştirme. Sonunda kurulanları ve takılanları ayrı ayrı bildir.
```

## Genel kullanım

[Git](https://git-scm.com/downloads) ve [Node.js 22.20+](https://nodejs.org/) ile, Claude Code'un kullandığı terminalde proje klasöründen çalıştır. Bu komutlar tüm bilgisayar yerine açık projeyi hedefler.

```bash
npx skills@1.9.0 add JuliusBrussee/caveman --skill caveman -a claude-code
npx skills@1.9.0 add vercel-labs/skills --skill find-skills -a claude-code
npx skills@1.9.0 add DietrichGebert/ponytail --skill ponytail -a claude-code
```

- **Impeccable:** `npx impeccable install --no-hooks` çalıştır, Claude Code ve proje kapsamını seç. [Resmî rehber](https://impeccable.style/tutorials/getting-started/). 
- Claude Code'u yeniden aç. Bu dört skill'i `/` menüsünde isimleriyle kontrol et.

## Graphify (ayrı onayla)

Graphify Claude Code ile uyumludur, ancak varsayılan dört skill'in dışında. Standart proje kurulumu Claude'un proje talimatlarını günceller ve `.claude/settings.json` dosyasına PreToolUse ve SessionStart hook'ları (belirli olaylarda çalışan komutlar) yazar. Ayar değişikliklerini istemiyorsan bu adımı atla.

Bu değişiklikleri **önceden açıkça onayladıysan**, [uv](https://docs.astral.sh/uv/getting-started/installation/) ile önce `uv tool install graphifyy`, ardından hedef projede `graphify claude install --project` çalıştır. Sonrasında ayar farkını incele ve Claude Code'da `/graphify` komutunu kontrol et. [Graphify kurulum belgeleri](https://github.com/Graphify-Labs/graphify#install) · [Hook'ları yazan kaynak kod](https://github.com/Graphify-Labs/graphify/blob/v8/graphify/install.py#L2432).

## İsteğe bağlı Claude Code paketleri

Bunlar Codex'te kurulu, fakat genel kurulum istemine dahil değil. Kullanacağın paketi seç. Aşağıdaki komutlar **Claude Code sohbetine** yazılır; paket proje ayarı, servis bağlantısı veya ayrı yetki gerektirebilir. [Resmî marketplace](https://github.com/anthropics/claude-plugins-official).

| Paket | Ne zaman seçilir? | Claude Code komutu |
| --- | --- | --- |
| Agentforce ADLC (7 skill) | Salesforce Agentforce geliştiriyorsan | `/plugin install agentforce-adlc@claude-plugins-official` |
| Apollo Skills (14 skill) | Apollo veya GraphQL projesinde çalışıyorsan | `/plugin install apollo-skills@claude-plugins-official` |
| Greptile (2 skill) | Greptile ile kod incelemesi yapıyorsan | `/plugin install greptile@claude-plugins-official` |

**REA:** `reverse-engineer-anything` Claude Code'u destekler, ancak yalnızca skill metnini eklemek REA bağlantısını kurmaz. İhtiyacın varsa [REA'nın resmî Claude Code kurulumu](https://rea.tools/get-started/) üzerinden ayrı kur ve erişimi onayla.

**Creator Stack:** Bu deponun kendi skill'idir. [Tam 6338 rehberindeki Creator Stack adımları](KURULUM.md#3-creator-stack-langgraph-rtk-ve-skills-cli) ile kurulur; genel skill paketine dahil değil.

[Tüm kaynak ve skill envanteri](SKILL-ENVANTERI.md) · [Tam 6338 araç kurulumu](KURULUM.md)

Uyumluluk kaynak belgelerinden doğrulandı; bu sayfa alıcının bilgisayarında kurulumun veya hesap bağlantısının test edildiği anlamına gelmez.
