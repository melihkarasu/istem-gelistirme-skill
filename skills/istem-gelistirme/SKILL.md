---
name: istem-gelistirme
description: >-
  Google'ın "70 of our most helpful tips and prompts of 2026" rehberindeki modern
  istem mühendisliği ilkelerini kullanarak kullanıcı istemlerini analiz eder,
  yapılandırır ve optimize eder. Kullanıcı bir istemi geliştirmek, yeniden yazmak,
  daha etkili hale getirmek, şablonlaştırmak veya ajantik/çok modlu bir iş akışına
  dönüştürmek istediğinde ("istemi geliştir", "istem yaz", "istem optimize et",
  "promptu geliştir") bu beceriyi kullan.
---

# İstem Geliştirme (Google 2026 İlkeleri)

Bu beceri (skill), Google'ın *70 of our most helpful tips and prompts of 2026* derlemesindeki
modern etkileşim ve istem tasarımı yaklaşımına göre ham veya zayıf istemleri
yüksek etkili, doğrulanabilir ve tekrar kullanılabilir istemlere dönüştürür.

## 1. Temel 5 Bileşenli Çerçeve

Her kapsamlı istemi şu beş yapı taşına göre kurgula:

1. **Rol + Uzmanlık (`Act as...`):** Modelin üstleneceği spesifik uzmanlık ve bakış açısı.
2. **Görev (`Task`):** Net, eylem odaklı ve ölçülebilir ana talimat.
3. **Bağlam (`Context`):** Hedef kitle, arka plan, ham notlar, kısıtlar veya bağlı kaynaklar.
4. **Çıktı Formatı (`Output Format`):** Beklenen yapı (ör. madde işaretleri, Markdown tablo, JSON, adım adım plan, e-posta taslağı).
5. **Kurallar ve Başarı Kriterleri (`Rules & Success Criteria`):** Ton, uzunluk, kaçınılacaklar, eylem fiili kullanımı ve doğrulama/kaynak gereksinimleri.

## 2. 2026 İstem Mühendisliği Prensipleri

İstemi geliştirirken aşağıdaki modern kalıpları uygun olduğu yerlerde uygula:

- **Ham Veriden Profesyonel Çıktıya:** Dağınık notları doğrudan hedef formata çevir; güçlü eylem fiilleri, net ton (ör. yönetici dili, teknik, sade) ve hedef uyumluluğu (ör. ATS uyumlu özgeçmiş) belirt.
- **Doğal Bağlayıcılar (Native Context):** Kullanıcıyı uzun metin kopyalamaya zorlamak yerine, varsa araç/kaynak referanslarını (Docs, Gmail, Drive, yerel dosyalar, web araması) isteme doğal biçimde dahil et.
- **Doğrulanabilirlik ve Kaynak Gösterimi:** Araştırma, veri doldurma veya özetleme görevlerinde tıklanabilir web kaynakları, satır/belge referansı veya "emin olmadığın veriyi işaretle" kuralı ekle.
- **Çok Modlu (Multimodal) Tasarım:** Görev görsel, ses veya ekran içeriyorsa girdi türünü ve odaklanılacak bölge/kriteri açıkça tanımla.
- **Sınırlandırılmış Ajantik Delegasyon (Bounded Agentic Delegation):** Çok adımlı işlerde (araştırma, tarayıcı otomasyonu, kodlama, abonelik/fatura taraması) net başlangıç, ara kontrol ve bitiş kriteri tanımla.
- **Tekrar Kullanılabilir Şablon (Skill Yaklaşımı):** Sık tekrarlanacak görevlerde değişken kısımları `[HEDEF_ROL]`, `[KONU]`, `[TARİH_ARALIĞI]` gibi yer tutucularla parametrik hale getir.

## 3. Uygulama Adımları

1. **Teşhis Et:** Kullanıcının verdiği istemdeki eksikleri belirle (belirsiz görev, eksik rol, tanımsız çıktı formatı, bağlam/kısıt eksikliği, doğrulama yokluğu).
2. **Netleştir (Gerekirse):** Kritik bir belirsizlik varsa en fazla 2-3 kısa soru sor; aksi halde makul varsayımlarla doğrudan geliştir ve varsayımları belirt.
3. **Yeniden Yaz:** Geliştirilmiş istemi tek tıkla kopyalanabilir bir kod bloğu içinde sun.
4. **İyileştirmeleri Özetle:** Neyi neden değiştirdiğini 3-5 kısa maddeyle açıkla.
5. **Şablonlaştır (İsteğe Bağlı):** Görev tekrar kullanılabilir nitelikteyse `[...]` yer tutuculu kısa bir şablon sürümü ekle.

## 4. Örnek Dönüşüm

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

## 5. Kalite Kontrol Listesi

Çıktıyı sunmadan önce kontrol et:
- [ ] Görev tek bir net sonuç tanımlıyor mu?
- [ ] Çıktı formatı ve ton açıkça belirtilmiş mi?
- [ ] Halüsinasyonu önleyen bir kural veya kaynak/doğrulama beklentisi var mı?
- [ ] Gereksiz dolgu cümleleri temizlenip net ve doğrudan bir dil kullanılmış mı?

## 6. Platformlar Arası Uyumluluk (Gemini, ChatGPT, Claude, Codex)

Bu becerideki ilkeler **modelden bağımsızdır (model-agnostic)**; yalnızca Gemini'de değil **ChatGPT, Claude (Claude Code dahil) ve Codex** gibi tüm modern LLM ve kodlama ajanlarında etkilidir.

- **Evrensel Kullanım:** 5 bileşenli çerçeve, doğrulama kuralları, çok modlu tanımlar, sınırlandırılmış ajantik delegasyon ve parametrik şablonlaştırma tüm platformlarda doğrudan sonuç kalitesini artırır.
- **Google Hizmetleri Entegrasyonu:** Google Drive, Gmail, Google Docs, Google Takvim ve Google Sheets gibi araçlara bağlanan *Doğal Bağlayıcılar* ilkesi:
  - **Gemini'de** doğrudan ekosistemin yerleşik (native) parçası olarak çalışır.
  - **ChatGPT, Claude ve Codex'te** ise yerleşik bağlayıcılar (**Connectors / Apps**) veya **Google Workspace MCP (Model Context Protocol)** sunucuları ayarlardan bir kez bağlanıp yetkilendirildikten sonra aynı şekilde kullanılabilir.
- **Diğer Bağlam Kaynakları:** Google dışı ortamlarda aynı ilkeyi yerel kod tabanı, yüklenen dosyalar, web araması veya ilgili MCP araçlarıyla uygula.

## 7. Kaynak ve Temel Maddeler

Bu beceri aşağıdaki resmi kaynaklardan yararlanılarak hazırlanmıştır:

- **X Paylaşımı (@NewsFromGoogle):** https://x.com/NewsFromGoogle/status/2135763894199050439
- **Resmi Google Blog Yazısı (21 Aralık 2026):** *70 of our most helpful tips and prompts of 2026* — https://blog.google/innovation-and-ai/technology/ai/google-ai-tips-2026/

### Kaynaktan Çıkarılan Temel Maddeler

1. **5 Bileşenli Yapılandırılmış İstem Çerçevesi:** `Act as...` (Rol + Uzmanlık), Görev, Bağlam, Çıktı Formatı ve Kurallar & Başarı Kriterleri (ör. ham notlardan güçlü eylem fiilleriyle ATS uyumlu özgeçmiş maddeleri üretme).
2. **Doğal Bağlayıcılar (Native Context / Connectors & MCP):** Uzun metinleri manuel kopyalamak yerine Gmail, Drive, Docs ve Photos gibi bağlı kaynaklara doğrudan referans verme.
3. **Doğrulanabilir Çıktı ve Kaynak Gösterimi:** Google Sheets `=AI` / *Fill with Gemini* gibi akışlarda tıklanabilir web kaynakları ve doğrulama kuralları talep etme.
4. **Çok Modlu (Multimodal) ve Gerçek Zamanlı Akışlar:** Sesli dikte, ekran/kamera paylaşımı, görsel işaretleme ve Google Meet 63 dilde canlı çeviri.
5. **Sınırlandırılmış Ajantik Delegasyon (Bounded Agentic Delegation):** Chrome otomasyonu, abonelik/fatura taraması ve geliştirici araçları (Gemini Docs MCP, Agent Skills) ile net sınırlara sahip çok adımlı iş akışları.
6. **Tekrar Kullanılabilir "Skill" / Şablon Yaklaşımı:** Sık kullanılan istemleri `[...]` yer tutuculu şablonlara ve tek tıkla çalışan becerilere dönüştürme.
7. **Güvenlik ve Doğrulama:** SynthID Detector ile yapay zeka medya doğrulaması, üçüncü taraf hesap erişimi ve gizlilik denetimleri.
