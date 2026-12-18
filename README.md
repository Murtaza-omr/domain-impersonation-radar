# رادار انتحال النطاقات والعلامات | Domain Impersonation Radar

**المبرمج مرتضى / Programmer Mortada** — أمن سيبراني دفاعي · حماية علامات / Defensive Cybersecurity · Brand Protection

🔗 **المعاينة الحية / Live preview:** https://murtaza-omr.github.io/domain-impersonation-radar/

## العربية

أداة حماية علامات حقيقية بالكامل في المتصفح، من نوع أدوات مكافحة الانتحال والتصيّد المنتشرة في أمريكا وأوروبا والنادر بالعربية:

- **توليد شبيهات حقيقي بـ11 تقنية:** حذف/تكرار/تبديل حروف، حرف مجاور بالكيبورد، تبديل حرف علّة، حروف متشابهة بصرياً (rn بدل m، و0 بدل o)، شرطة، كلمات خداع (login/secure/verify…)، تبديل الامتداد TLD، جمع/مفرد، وقلب بِت واحد (bitsquatting) — مرتّبة بالأولوية وبتناوب كل التقنيات حتى لا تُقصى تقنية مختارة، مع تشابه اسم Levenshtein.
- **فحص حي في DNS** عبر DNS-over-HTTPS (Cloudflare أو Google): أيّ الشبيهات نشط بموقع (A/AAAA) أو بريد (MX حقيقي — يُستثنى MX الصفري «0 .»)، أيّها موجود في DNS بلا موقع، وأيّها لا وجود له في DNS؛ والاستعلامات الجزئية الفاشلة تُعلَّم بـ«؟» ولا تُقرأ كغياب. مع مهلة لكل استعلام وإيقاف فوري وشريط تقدّم وفحص نطاقك الأصلي كخط أساس، وتطبيع النطاقات الفرعية وco.uk وIDN العربي (Punycode).
- **لوحة تحكم بارزة:** 8 مؤشرات حقيقية + رادار متحرّك بنقاط حية من نتائجك ودرجة تعرّض العلامة /100 + أشرطة تقنيات + أخطر الشبيهات + سجل أحداث.
- **درجة خطورة شفافة** لكل نطاق بمعادلة معلنة كاملة داخل المشروع (تشابه الاسم، النشاط، البريد، كلمة خداع، حرف متشابه، تبديل امتداد، امتداد رخيص، وسقوف للحالات غير الموثّقة)، ودرجة تعرّض لا تنخفض عند ظهور شبيه نشط جديد.
- **قائمة مراقبة** بالنجمة ★ محفوظة على جهازك، و**تنبيه «جديد منذ آخر فحص»** عادل عند إعادة فحص نفس العلامة: يفرّق ما صار نشطاً فعلاً عمّا ظهر أول مرة لاتساع نطاق الفحص.
- **تصفية وترتيب وتصدير** CSV/JSON (للنتائج المُصفّاة) ونسخ تقرير شامل لأخطر 10 نشطة لفريقك أو لمسجّل النطاقات.
- **صابونة AI** 🔴 مساعد داخل المشروع يجيب عن فحصك الحالي من بياناتك الفعلية، وأسئلة عامة عبر خدمة صابونة — دون أي مفتاح API منك.
- ثنائي اللغة عربي RTL / إنجليزي LTR، تصميم زجاجي حديث بأنيميشن وأيقونات متحركة، يعمل على الهاتف.

**الصدق والأمان:** الفحص DNS فقط — لا تُفتح المواقع الشبيهة ولا يُتصل بخوادم الويب لها أبداً (قد تكون خبيثة)، لكن استعلامات DNS تصل بطبيعتها لخوادم DNS الخاصة بها، ولا يُستعلم WHOIS؛ «لا وجود في DNS» تعني غير مسجّل أو مسجّل بلا DNS، ووجود سجل لا يثبت الخبث وحده، و«يستقبل بريداً» تعني وجود MX حقيقي. بياناتك وصابونة المحلية لا تغادر جهازك. لا تدخل كلمة مرورك أبداً في موقع شبيه «للتجربة».

### طريقة الاستخدام
1. أدخل نطاق علامتك الحقيقي (مثل موقع شركتك) واختر عدد المرشّحين ومحلّل DNS والتقنيات.
2. اضغط «توليد + فحص حي» وانتظر اكتمال شريط التقدّم (يمكنك الإيقاف بأي وقت).
3. اقرأ لوحة التحكم: كم شبيهاً يعمل، كم يستقبل بريداً، ودرجة تعرّض علامتك.
4. رتّب بالأخطورة، صفِّ بالحالة/التقنية، وعلّم ما يقلقك بنجمة لقائمة المراقبة.
5. أعد الفحص دورياً لتنبيه الشبيهات الجديدة، وصدّر CSV/JSON للتوثيق أو بلاغ إزالة.

## English

A fully real in-browser brand-protection tool, of the anti-impersonation / anti-phishing kind common in the US and Europe, rare in Arabic:

- **Real lookalike generation with 11 techniques:** letter omission/duplication/transposition, keyboard neighbours, vowel swaps, visual homoglyphs (rn for m, 0 for o), hyphenation, deception keywords (login/secure/verify…), TLD swaps, plural/singular, and single-bit flips (bitsquatting) — priority-ordered with all chosen techniques interleaved so none is crowded out, plus Levenshtein name similarity.
- **Live DNS checking** over DNS-over-HTTPS (Cloudflare or Google): which lookalikes are active with a site (A/AAAA) or mail (real MX — null MX "0 ." excluded), which are present in DNS with no site, and which have no DNS presence; failed partial queries are marked "?" and never read as absence. With per-query timeout, instant stop, progress bar, your original domain checked as a baseline, and subdomain / co.uk / Arabic IDN (Punycode) normalization.
- **Prominent dashboard:** 8 real indicators + an animated radar with live blips from your results and a brand exposure score /100 + technique bars + riskiest lookalikes + event log.
- **Transparent risk score** per domain with the full formula stated in the project (name similarity, activity, mail, deception keyword, homoglyph, TLD swap, cheap TLD, caps for unverified states), and an exposure score that never drops when a new active lookalike appears.
- **Star ★ watchlist** saved on your device, and a fair **"new since last scan" alert** when re-scanning the same brand, separating truly newly-active lookalikes from first appearances due to a wider scan scope.
- **Filter, sort and export** CSV/JSON (of the filtered rows), plus a copyable whole-scan report of the riskiest 10 active for your team or a registrar.
- **Sabouna AI** 🔴 in-project assistant answering about your current scan from your actual data, plus general questions via the Sabouna service — no API key from you.
- Bilingual Arabic RTL / English LTR, modern glass design with animation and animated icons, phone-friendly.

**Honesty & safety:** DNS-only — lookalike sites are never opened and their web servers never contacted (they may be malicious), though DNS queries by nature reach their DNS servers, and WHOIS is not queried; "no DNS presence" means unregistered or registered without DNS, a record alone does not prove malice, and "accepts mail" means a real MX record exists. Your data and local Sabouna answers never leave your device. Never type your password into a lookalike site "to test it".

### How to use
1. Enter your real brand domain (e.g. your company site); choose candidate count, DNS resolver and techniques.
2. Press "Generate + live check" and watch the progress bar (you can stop anytime).
3. Read the dashboard: how many lookalikes resolve, how many accept mail, and your exposure score.
4. Sort by risk, filter by status/technique, and star what worries you into the watchlist.
5. Re-scan periodically for new-lookalike alerts; export CSV/JSON for documentation or a takedown report.

---

**المبرمج مرتضى / Programmer Mortada** · أمن سيبراني دفاعي — حماية ورصد وتحليل فقط، لا اختراق ولا أدوات هجومية / Defensive security only — protection, monitoring and analysis, no hacking or offensive tooling.
