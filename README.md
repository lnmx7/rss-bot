# RSS Feed Notifier Bot

> A bot that follows RSS or Atom feeds from any blog, channel, or news site and automatically posts new items to the channel you choose. Existing items are skipped when a feed is added, and internal or private-network URLs are rejected.

[🌐 Live page / صفحة المشروع](https://ahmadds.qzz.io/w/rss-bot) · [⬇️ Download / تحميل](https://github.com/lnmx7/rss-bot/archive/refs/heads/main.zip)

**Version:** 1.0.0  
**Language:** JavaScript  
`Discord` `Bot` `JavaScript` `Node.js` `discord.js` `RSS` `Notifications` `Automation`

## 🚀 طريقة التشغيل
1. نزّل المشروع وفك الضغط عنه، ثم ثبّت Node.js 18 أو أحدث
2. أنشئ بوتاً من Discord Developer Portal وانسخ التوكن و Application ID
3. انسخ `.env.example` إلى `.env` وضع DISCORD_TOKEN و CLIENT_ID، واختيارياً POLL_MINUTES لتحديد وقت الفحص
4. ادعُ البوت للسيرفر بصلاحيتي `bot` و`applications.commands` مع صلاحية الإرسال في الروم
5. ثبّت الحزم عن طريق {{أمر تثبيت الحزم}} ثم شغّل {{أمر التشغيل}}
6. استخدم `/feed-add` مع رابط https وروم، و`/feed-list` لعرض المتابعات، و`/feed-remove` للحذف

## 📝 بالعربي

**بوت متابعة RSS والإشعارات**

بوت يتابع روابط RSS أو Atom لأي مدونة أو قناة أو موقع أخبار، وينشر تلقائياً أي محتوى جديد في الروم اللي تحدده. يتجاهل المحتوى الموجود وقت الإضافة، ويرفض الروابط الداخلية وإعادة التوجيه لعناوين خاصة. مناسب لتحديثات المحتوى والأخبار في السيرفر.

---
Made with ❤️ — more projects at https://ahmadds.qzz.io

📦 [All versions / كل الإصدارات](https://github.com/lnmx7/rss-bot/releases)
