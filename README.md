# İstem Geliştirme Becerisi (`istem-gelistirme`)

Google'ın **"70 of our most helpful tips and prompts of 2026"** rehberindeki modern istem mühendisliği ilkelerini temel alarak ham veya zayıf istemleri analiz eden, yapılandıran ve optimize eden, **platformdan bağımsız** bir yapay zeka becerisidir.

> **Beceri (Skill) dosyası:** [`skills/istem-gelistirme/SKILL.md`](./skills/istem-gelistirme/SKILL.md)

## Ne İşe Yarar?

- Belirsiz veya eksik istemleri **5 bileşenli çerçeveye** göre yeniden yapılandırır (*Rol + Uzmanlık, Görev, Bağlam, Çıktı Formatı, Kurallar & Başarı Kriterleri*).
- Halüsinasyon riskini azaltan doğrulama, kaynak gösterimi ve sınır kuralları ekler.
- Çok adımlı işler için **sınırlandırılmış ajantik delegasyon** (başlangıç, ara kontrol ve bitiş kriterleri) tanımlar.
- Sık kullanılan görevleri `[...]` yer tutuculu **tekrar kullanılabilir şablonlara** dönüştürür.
- Geliştirilmiş istemi doğrudan kopyalanabilir bir kod bloğu içinde ve yapılan iyileştirmelerin özetiyle birlikte sunar.

## Desteklenen Platformlar ve Kurulum

Bu beceri içindeki ilkeler **modelden bağımsızdır (model-agnostic)**; Antigravity, Gemini, ChatGPT, Claude / Claude Code ve Codex dahil tüm modern LLM ve kodlama araçlarında etkilidir.

| Platform | Kurulum / Kullanım Yeri |
| :--- | :--- |
| **Antigravity** | Global: `~/.gemini/config/skills/istem-gelistirme/SKILL.md` veya proje içi: `.agents/skills/istem-gelistirme/SKILL.md` |
| **Claude / Claude Code** | Proje içi: `.claude/skills/istem-gelistirme/SKILL.md`, `CLAUDE.md` veya Claude Projects talimatları |
| **Codex** | `AGENTS.md` veya ilgili yerel beceri (skill) klasörü |
| **ChatGPT** | Custom Instructions veya ChatGPT Projects talimatları |
| **Gemini** | Gems talimatları veya doğrudan sohbet bağlamı |

### Google Workspace Hizmetleriyle Kullanım (Connectors & MCP)

Becerideki **Doğal Bağlayıcılar** ilkesi Google Drive, Gmail, Google Docs, Google Takvim ve Google Sheets gibi hizmetlerle birlikte kullanılabilir:

- **Gemini'de** bu bağlantılar doğrudan ekosistemin yerleşik (native) parçası olarak gelir.
- **ChatGPT, Claude ve Codex'te** ise ilgili yerleşik bağlayıcılar (**Connectors / Apps**) veya **Google Workspace MCP (Model Context Protocol)** sunucuları ayarlardan bir kez bağlanıp yetkilendirildikten sonra aynı yaklaşım birebir işe yarar.
- Google dışı senaryolarda aynı ilke yerel kod tabanı, yüklenen dosyalar, web araması veya ilgili MCP araçlarıyla uygulanır.

## Örnek Kullanım

**Zayıf İstem:**
> İş deneyimlerimle ilgili notlarımdan özgeçmiş maddeleri yaz.

**Geliştirilmiş İstem:**
```text
Act as a professional resume writer. Use my raw, unedited notes about my past work
and turn them into four high-impact resume bullets for a [TARGET_ROLE] role.
- Start each bullet with a strong action verb.
- Emphasize measurable outcomes where present in my notes; do not invent metrics.
- Keep the tone executive, clear, and ATS-friendly.
- Output only the four bullet points in Markdown.

Raw notes:
[PASTE_NOTES_HERE]
```

## Kaynak ve Temel Maddeler

Bu beceri aşağıdaki resmi kaynaklardan yararlanılarak oluşturulmuştur:

- **X Paylaşımı (@NewsFromGoogle):** https://x.com/NewsFromGoogle/status/2135763894199050439
- **Resmi Google Blog Yazısı (21 Aralık 2026):** *70 of our most helpful tips and prompts of 2026* — https://blog.google/innovation-and-ai/technology/ai/google-ai-tips-2026/

### Kaynaktan Alınan Temel Maddeler

1. **5 Bileşenli Yapılandırılmış İstem Çerçevesi:** `Act as...` (Rol + Uzmanlık), Görev, Bağlam, Çıktı Formatı ve Kurallar & Başarı Kriterleri (ör. ham notlardan güçlü eylem fiilleriyle ATS uyumlu özgeçmiş maddeleri üretme).
2. **Doğal Bağlayıcılar (Native Context / Connectors & MCP):** Uzun metinleri manuel kopyalamak yerine Gmail, Drive, Docs ve Photos gibi bağlı kaynaklara doğrudan referans verme.
3. **Doğrulanabilir Çıktı ve Kaynak Gösterimi:** Google Sheets `=AI` / *Fill with Gemini* gibi akışlarda tıklanabilir web kaynakları ve doğrulama kuralları isteme.
4. **Çok Modlu (Multimodal) ve Gerçek Zamanlı Akışlar:** Sesli dikte, ekran/kamera paylaşımı, görsel işaretleme ve Google Meet 63 dilde canlı çeviri.
5. **Sınırlandırılmış Ajantik Delegasyon (Bounded Agentic Delegation):** Chrome otomasyonu, abonelik/fatura taraması ve geliştirici araçları (Gemini Docs MCP, Agent Skills) ile net sınırlara sahip çok adımlı iş akışları.
6. **Tekrar Kullanılabilir "Skill" / Şablon Yaklaşımı:** Sık kullanılan istemleri `[...]` yer tutuculu şablonlara ve tek tıkla çalışan becerilere dönüştürme.
7. **Güvenlik ve Doğrulama:** SynthID Detector ile yapay zeka medya doğrulaması, üçüncü taraf hesap erişimi ve gizlilik denetimleri.

## Lisans

Bu depo özgürce kullanılabilir ve uyarlanabilir.
