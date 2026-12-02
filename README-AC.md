# AC Studio: yapay zekâ test telefonları

Bu repo [mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers) şablonundan açıldı (MIT).
Her test profili için GitHub Actions'ta bir telefon (tarayıcı, Android emülatörü veya iOS simülatörü)
açılır, bir Claude ajanı o profille siteyi/uygulamayı gezer ve ekran görüntülü hata raporu yazar.

## Bizim değişikliklerimiz
- Kullanılmayan workflow'lar silindi (demo sitesi, sürüm, testler, GitLab). Sadece `agent-testers.yml` var.
- Bütün action'lar commit SHA'sına sabitlendi (etiket taşınırsa kod değişmesin).
- `personas.json` içine Türkçe web profilleri eklendi: `ayse` (iPhone SE, satıcı), `murat` (Galaxy S24, koyu tema,
  paket karşılaştırır), `deniz` (iPhone 15 Pro Max, muhasebeci, yasal sayfalar, yüksek kontrast).
  İngilizce sayfa için şablondaki `tom` (iPhone SE, en-GB) kullanılır.

## Güvenlik
- Raporlar, ekran görüntüleri ve loglar şifreli yüklenir (AES-256 + RSA-4096). Açan özel anahtar sadece
  Alper'in PC'sinde: `%USERPROFILE%\.mobile-agent-testers\alpercngz_ac-agent-testers.pem`. **Kaybolursa eski
  raporlar açılmaz; repoya asla koyma.**
- Model ücreti `ANTHROPIC_API_KEY` secret'ından (API kredisi) ödenir. Anahtar sadece GitHub secret'ında durur.
- Repo herkese açık: koşu girdileri (URL, profil adları) herkese görünür. Gizli bir adres gerekiyorsa secret kullan.
- Ayrıntılı inceleme: 2 Ara 2026, `agent-testers-guvenlik.md` (oturum notları).

## Nasıl koşturulur
Web (yayındaki bir sayfa, ucuz model):
```powershell
gh workflow run agent-testers.yml -R alpercngz/ac-agent-testers -f web_personas=ayse,murat,deniz,tom -f web_url=https://alpercengiz.com/acfatura/ -f android_personas=none -f ios_personas=none -f model=haiku
```
Takip: `gh run watch -R alpercngz/ac-agent-testers`

Raporları indir ve aç (Git Bash'te, repo klasöründe):
```bash
bash scripts/collect.sh <run_id>
```
Sonuç `runs/<run_id>/` altına iner (`.gitignore`'da, repoya girmez). Windows'ta `python3` yoksa özet atlanır; özet için:
```bash
/c/Users/alper/AppData/Local/Programs/Python/Python312/python.exe scripts/summarize.py runs/<run_id> > runs/<run_id>/SUMMARY.md
```
Raporlar 14 gün sonra GitHub'dan silinir: önce indir.

## Maliyet
- GitHub Actions: açık repoda ücretsiz (iOS/macOS dahil).
- Model: testçi başına Sonnet ≈ $0,22, Haiku bunun 4–20'de biri. 4 profillik bir Haiku web koşusu birkaç on sent.
- Anthropic konsolunda aylık harcama sınırı koy (öneri $10).

## Alışkanlık
Bir site veya uygulama sürümünü yayına almadan önce: 4 profil, `model=haiku`, bir koşu. Çıkan bir hatayı
dosyalamadan önce ekran görüntülerine bak; gerekirse aynı profille `model=sonnet` ile doğrula.

## Hedefler
| Ürün | Adres / kaynak | Not |
|---|---|---|
| AC Fatura | https://alpercengiz.com/acfatura/ , https://faturaservisi.com | Tanıtım sayfaları; Shopify yönetim paneline testçi giremez |
| AC Pazaryerleri | https://alpercengiz.com/acpazaryerleri/ | Tanıtım sayfası |
| Kluki (Android) | EAS `preview` APK (link `BUILD_ARGS` secret'ında) | Sonra |
