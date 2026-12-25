# Privacy Policy · سیاست حفظ حریم خصوصی — PAPA PULSE

*Last updated: December 2026*

## English

**PAPA PULSE** is an offline-first music player designed with privacy by default. We do **not** run user accounts, tracking SDKs, advertising networks, or analytics telemetry.

### 1. Local Media & App Data
- All audio files, playlists, listening history, favorites, audio features, and cached lyrics stay **exclusively on your device**.
- On Android, audio storage permission (`READ_MEDIA_AUDIO` / `READ_EXTERNAL_STORAGE`) is used solely to scan and play your local music files, and `FOREGROUND_SERVICE_MEDIA_PLAYBACK` / `POST_NOTIFICATIONS` are used solely for background playback and media controls.

### 2. Optional Online Requests
Online features can be disabled at any time in Settings. When enabled and triggered by you:
- **Lyrics & Metadata Lookup:** Only the track title, artist name, album, or duration (never your audio file or personal identity) may be sent to public music metadata/lyrics services (`LRCLIB`, `Deezer`, `iTunes`, `NetEase`, `Lyrics.ovh`, `Radeeeef`) to fetch synchronized lyrics or cover art.
- **Optional AI Sync / Lyric Finder:** If you voluntarily enter your own API key (e.g., Gemini, OpenAI, Groq, or Genius), your key is stored locally on your device (encrypted via Windows DPAPI on desktop) and sent directly from your device to the provider you chose when you run an AI request. We never see, proxy, or store your keys.
- **Update Check (Desktop):** The Windows build checks GitHub Releases (`papagit-ss/PAPA-PULSE-Releases`) to notify you of new versions and verifies SHA-256 integrity before updating.

### 3. Data Sharing & Contact
We do not collect, sell, or share personal data with third parties. If you have questions or support requests, contact us at **contact.parasis@gmail.com** or open an issue at [github.com/papagit-ss/PAPA-PULSE-Releases/issues](https://github.com/papagit-ss/PAPA-PULSE-Releases/issues).

---

## فارسی

اپلیکیشن **PAPA PULSE** یک موزیک‌پلیر آفلاین‌محور است و **هیچ‌گونه حساب کاربری، تبلیغات، ردیابی (Tracking) یا جمع‌آوری اطلاعات شخصی** ندارد.

1. **فایل‌های صوتی و اطلاعات محلی:** تمام آهنگ‌ها، پلی‌لیست‌ها، علاقه‌مندی‌ها و متن‌های ذخیره‌شده صرفاً روی دستگاه خودتان باقی می‌مانند. مجوز دسترسی به حافظه صوتی در اندروید فقط برای خواندن و پخش آهنگ‌های گوشی شما و مجوز پخش پس‌زمینه فقط برای کنترل پخش در نوتیفیکیشن است.
2. **درخواست‌های آنلاین اختیاری:** در صورت روشن بودن قابلیت‌های آنلاین در تنظیمات، هنگام جستجوی متن یا کاور آهنگ، فقط نام آهنگ، نام هنرمند یا مدت‌زمان آن (و هرگز فایل صوتی یا اطلاعات شخصی شما) به سرویس‌های عمومی (`LRCLIB`، `Deezer`، `iTunes`، `NetEase`، `Lyrics.ovh`، `ردیف`) ارسال می‌شود.
3. **کلیدهای API اختیاری کاربر:** در صورت وارد کردن کلید شخصی هوش مصنوعی (مثل Gemini یا OpenAI)، این کلید فقط به شکل محلی و رمزنگاری‌شده روی دستگاه خودتان ذخیره شده و مستقیم به همان سرویس‌دهنده ارسال می‌شود.
4. **ارتباط و پشتیبانی:** برای هرگونه پرسش، پشتیبانی یا گزارش مشکل از طریق ایمیل **contact.parasis@gmail.com** یا بخش [Issues مخزن رسمی](https://github.com/papagit-ss/PAPA-PULSE-Releases/issues) با ما در ارتباط باشید.
