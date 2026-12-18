# God of War Co-op — Two-Player Mod

**A second Kratos on a second controller — for God of War on PlayStation 2 running in PCSX2.**

[English](#english) · [فارسی](#فارسی) · [العربية](#العربية)

![Kratos portrait](images/kratos-portrait.webp)

| | |
|---|---|
| Game | God of War (PlayStation 2, US release) — serial `SCUS-97399`, PCSX2 CRC `D6385328` |
| Emulator | PCSX2 2.0 or newer (Windows) |
| Needs | Your own ISO and BIOS — nothing from the game is included |
| Made by | [Persian Game](https://youtube.com/@persiangame_fa?si=4eA6dyX9777HWrjk) |

<p>
<img src="images/hydra-battle.webp" width="49%" alt="Hydra battle">
<img src="images/kratos-vs-hydra.webp" width="49%" alt="Kratos facing the Hydra">
</p>

---

<a id="english"></a>
# English

> GOD OF WAR • TWO-PLAYER MOD — *Two players. One legend.*

## Setup

### What you need

You need your own copies of both items. Neither is included.

- PCSX2 version 2.0 or newer, installed and working with a BIOS. Complete its first-time setup before installing the mod.
- God of War (US release), as a plain .iso disc image. Required serial: SCUS-97399. Other regions and Greatest Hits re-pressings with a different program are not supported.

1. Extract the mod folder somewhere permanent (not inside the ZIP and not in a folder you plan to delete).
2. Close PCSX2.
3. Double-click Install.bat. If Python is missing, accept the offered installation, then run Install.bat again.
4. In the installer, select pcsx2-qt.exe and your game ISO, then press Install.
5. In PCSX2, configure the second controller: Settings → Controllers → Controller Port 2. Select DualShock 2 and map it; Automatic Mapping works for most gamepads.

> **What the installer changes**  
> For this game: cheats and the 128 MB memory option are enabled. For PCSX2 globally: the PINE connection is enabled on slot 28011. Backups of changed settings are kept with the suffix .before-coop-mod. The installer also adds SCUS-97399_D6385328.pnach to the cheats folder. Your ISO and memory-card saves are not modified.

## Starting a game

1. Double-click Play God of War Co-op.bat (or the desktop shortcut). PCSX2 opens with the game and a small black mod window appears. Keep that window open.
2. Load your save from the memory card, or start a new game.
3. A few seconds after you can move Kratos, player 2 appears beside him. The mod window reports “two players active”.

> ⚠️ **Save states**  
> Save states made before installing this mod, or with an older mod version, will not work correctly. Load from the memory card first. Save states created after that are fine.

## Controls

Both players use the normal God of War controls. These are the extra controls.

| Who | Button | Action |
|---|---|---|
| Player 2 | `Select` | Toggles merge mode (experimental): player 2 steps into player 1 and leaves the picture, and player 1 gets a helmet on the head to show it. Press again and player 2 comes back beside player 1. If player 2 is stuck or left behind, press Select twice. |
| Either player | Hold Circle beside a downed partner | Revive. Takes two seconds; a percentage counter appears while the helper crouches and holds the button. |
| Player 1 | `Start` / `Select` | Pause and upgrade menu, as usual. Menus are controlled by player 1. |

## How it plays

### On screen

- Player 2’s health and magic bars appear mirrored in the top-right corner, with his Rage helmet at the bottom left. The bars move down when a boss health bar appears.
- If a player is off screen, P1 or P2 appears at the screen edge in their direction.
- The camera follows the point between both players. If they get too far apart, player 2 is brought back.

### Shared between players

- Red orbs, upgrades, weapons and magic are shared: purchases by player 1 apply to both.
- Health and magic collected from chests and orbs go to both players.
- Players cannot hurt each other.

### Going down

- A player who runs out of health is downed, not dead. Their partner has 20 seconds to revive them; they return with one quarter of their health.
- If the timer expires, or both players are down at once, the game uses its normal death flow and both restart at the checkpoint.

### Bosses and button prompts

- Either player can stun a boss. Either can grab it with Circle to begin a button sequence; the player who grabs it performs the sequence.
- Doors, levers, chests and save points work for both players. Entering a door or new area takes both players together.

### Extras

- Pre-rendered videos can be skipped with a button press.
- A credit line, YT : PERSIANGAME_FA, is shown at the bottom of the screen.

## Known issues and limits

### Not tested yet

- Most of the game. Testing has mainly covered the opening ship/Hydra section and the final Ares fight. Later levels, puzzles and scripted sequences have not been fully tested in co-op. Expect rough edges; player 2’s Select resolves many stuck situations. Save often.
- Portable PCSX2 installations and PCSX2 versions older than 2.0.

### Known issues

- Enemies may continue moving briefly in some pause situations.
- Player 2 disappears for a few seconds while saving or when the game changes weapons, then returns.
- Player 2’s health bars move down when a boss health bar appears; with some bosses they may still overlap slightly.
- For prompts, doors and boss grabs, the game treats the last person who pressed an action button as the active player. If a prompt does not appear, press an attack button first.
- Old save states (created before installation or with an older mod version) do not work correctly. Load from the memory card instead.

### Limits

- Both players share one PC and one screen. There is no online play.
- Player 2 wears the Ares armor to tell the two characters apart. Other player-2 costumes do not work reliably, and bonus costumes can prevent grabbing enemies or using doors; if that happens, please report it.
- Menus, pausing and saving belong to player 1.
- Windows only; US disc SCUS-97399 in plain .iso format only.
- The mod communicates with PCSX2 through PINE, which serves one program at a time. Other tools using PINE cannot run at the same time.

## Troubleshooting

| What you see | What to do |
|---|---|
| Player 2 never appears; the black window says “cannot talk to PCSX2”. | PINE is off. In PCSX2, open Settings → Advanced → PINE Settings and enable it on slot 28011. If Advanced is hidden, enable Tools → Show Advanced Settings. Restart PCSX2. |
| The black window says “NEW two-player code is ready…” or the game crashes shortly after loading. | Cheats or 128 MB RAM is disabled for this game. Right-click the game in PCSX2 → Properties. Under Cheats, enable Enable Cheats; under Advanced, enable Enable 128MB RAM. Close PCSX2 and launch using the Play shortcut. |
| The window says “waiting for gameplay”. | This is normal in menus, loading screens, cutscenes and while paused. It continues once you can control Kratos. |
| Player 2 appears, but the second controller does nothing. | Controller Port 2 has not been mapped in PCSX2. Configure it under Settings → Controllers. |
| The game behaves strangely after loading a save state. | That is an old state. Load from the memory card and create a new state. |
| Player 2 is stuck, fell or was left behind. | Press Select on player 2’s controller twice (merge, then split). |
| Install.bat says the disc is a different version. | The mod supports only the exact US program SCUS-97399 (PCSX2 CRC: D6385328). |
| You moved PCSX2, the ISO or the mod folder. | Run Install.bat again. |
| Something else happened. | Report it on the project’s GitHub Issues page. Include the last message shown in the black window, your PCSX2 version and the place in the game where it happened. |

## Removing the mod

Close PCSX2, double-click Uninstall.bat in the mod folder, then delete the folder. It removes the cheat file, desktop shortcut and launcher, and restores this game’s PCSX2 settings.

### Manual removal

1. Delete SCUS-97399_D6385328.pnach from PCSX2’s cheats folder (usually Documents\PCSX2\cheats). If a .before-coop-mod backup is beside it, restore that backup.
2. Delete the mod folder and desktop shortcut.
3. Optional: in PCSX2’s gamesettings folder, replace SCUS-97399_D6385328.ini with its .before-coop-mod backup.

Start the game from PCSX2 as usual; it will be single-player again. Your memory-card saves remain normal game saves.

## Donate to Persian Game

Donate to help us create more mods, add new co-op experiences, and bring more projects to life.

**For supporters in Iran** — Donate securely through the Iranian payment page: [Daramet](https://daramet.com/Persiangame_fa)

**For international supporters** — Send USDT using the BNB Smart Chain (BEP20) network only.

```
0x3d93400557BA2816dA5413F4469E8377D3D881e3
```

> **USDT · BEP20** — Important: Select BEP20 / BNB Smart Chain. Do not send USDT through ERC20, TRC20 or another network. Funds sent on the wrong network may be lost.

### Follow Persian Game

Follow us for project updates, new releases, and more mods.

[Telegram](https://t.me/persiangame_fa) · [YouTube](https://youtube.com/@persiangame_fa?si=4eA6dyX9777HWrjk) · [Instagram](https://www.instagram.com/persiangame.fa?igsh=MWdqYWF0bWx3Z2o1OA==)

Thank you for supporting independent game localization.

## About this mod

A fan-made, non-commercial mod. It is not affiliated with, endorsed by or sponsored by Sony Interactive Entertainment or Santa Monica Studio. God of War is a trademark of Sony Interactive Entertainment. The mod contains none of the game’s files: it requires your own copy and builds its patch locally on your PC.

---

<a id="فارسی"></a>
<div dir="rtl" align="right">

# فارسی

> خدای جنگ • مود دونفره — *دو بازیکن؛ یک افسانه*

یک کراتوس دیگر با دسته دوم؛ برای نسخه پلی‌استیشن ۲ بازی God of War روی شبیه‌ساز PCSX2.

## نصب و راه‌اندازی

### موارد موردنیاز

باید نسخه‌های خودتان از هر دو مورد زیر را داشته باشید؛ هیچ‌کدام همراه مود ارائه نمی‌شوند.

- شبیه‌ساز PCSX2 نسخه ۲ یا جدیدتر، نصب‌شده و آماده اجرا به‌همراه BIOS. پیش از نصب مود، راه‌اندازی اولیه شبیه‌ساز را کامل کنید.
- نسخه آمریکایی God of War با فایل دیسک ISO معمولی. شناسه الزامی: SCUS-97399. نسخه‌های مناطق دیگر و چاپ‌های Greatest Hits با برنامه متفاوت پشتیبانی نمی‌شوند.

1. پوشه مود را در محلی دائمی از حالت فشرده خارج کنید؛ نه داخل فایل ZIP و نه در پوشه‌ای که قصد حذف آن را دارید.
2. PCSX2 را ببندید.
3. روی Install.bat دوبار کلیک کنید. اگر پایتون نصب نیست، نصب پیشنهادی را تأیید کنید و سپس Install.bat را دوباره اجرا کنید.
4. در نصب‌کننده، مسیر pcsx2-qt.exe و فایل ISO بازی را انتخاب کنید و Install را بزنید.
5. در PCSX2 دسته دوم را تنظیم کنید: Settings → Controllers → Controller Port 2. گزینه DualShock 2 را انتخاب و دکمه‌ها را نگاشت کنید؛ Automatic Mapping برای بیشتر دسته‌ها مناسب است.

> **نصب‌کننده چه چیزهایی را تغییر می‌دهد؟**  
> فقط برای این بازی: چیت‌ها و گزینه حافظه ۱۲۸ مگابایتی فعال می‌شوند. در تنظیمات کلی PCSX2: ارتباط PINE روی درگاه ۲۸۰۱۱ فعال می‌شود. از فایل‌های تنظیمات تغییرکرده با پسوند .before-coop-mod نسخه پشتیبان نگه داشته می‌شود. همچنین فایل SCUS-97399_D6385328.pnach در پوشه cheats قرار می‌گیرد. فایل ISO و ذخیره‌های مموری‌کارت تغییر نمی‌کنند.

## شروع بازی

1. روی Play God of War Co-op.bat یا میانبر دسکتاپ دوبار کلیک کنید. PCSX2 همراه بازی باز می‌شود و یک پنجره مشکی کوچک مربوط به مود ظاهر می‌شود؛ آن را نبندید.
2. ذخیره خود را از مموری‌کارت بارگذاری کنید یا بازی جدیدی آغاز کنید.
3. چند ثانیه پس از آنکه کنترل کراتوس را به دست گرفتید، بازیکن دوم کنار او ظاهر می‌شود. پیام «two players active» در پنجره مود نمایش داده می‌شود.

> ⚠️ **وضعیت‌های ذخیره (Save State)**  
> ذخیره‌هایی که پیش از نصب مود یا با نسخه قدیمی‌تر آن ساخته شده‌اند، درست کار نمی‌کنند. ابتدا بازی را از مموری‌کارت بارگذاری کنید؛ ذخیره‌های سریع جدید پس از آن مشکلی ندارند.

## کنترل‌ها

هر دو بازیکن از کنترل‌های معمول God of War استفاده می‌کنند. موارد زیر کنترل‌های اضافه مود هستند.

| بازیکن | دکمه | عملکرد |
|---|---|---|
| بازیکن دوم | `Select` | روشن و خاموش کردن حالت ادغام (آزمایشی): بازیکن دوم داخل بازیکن اول می‌رود و از تصویر خارج می‌شود و برای نشان دادن آن، کلاهخودی روی سر بازیکن اول ظاهر می‌شود. با فشار دوباره، بازیکن دوم کنار بازیکن اول برمی‌گردد. اگر بازیکن دوم گیر کرده یا عقب مانده، دو بار Select را بزنید. |
| هر دو بازیکن | نگه‌داشتن Circle کنار همراه زمین‌خورده | احیا؛ دو ثانیه طول می‌کشد. هنگام نگه‌داشتن دکمه، درصد پیشرفت نمایش داده می‌شود و بازیکن احیاکننده خم می‌شود. |
| بازیکن اول | `Start` / `Select` | مانند حالت عادی برای توقف بازی و باز کردن منوی ارتقا استفاده می‌شوند. کنترل منوها با بازیکن اول است. |

## نحوه بازی

### نمایش روی صفحه

- نوار سلامتی و جادوی بازیکن دوم به‌صورت آینه‌ای در گوشه بالا سمت راست و کلاهخود ریج او در پایین سمت چپ دیده می‌شود. هنگام نمایش نوار سلامتی باس، نوارها به پایین جابه‌جا می‌شوند.
- اگر یکی از بازیکنان خارج از تصویر باشد، نشان P1 یا P2 در لبه صفحه و در جهت او نمایش داده می‌شود.
- دوربین نقطه بین دو بازیکن را دنبال می‌کند. اگر بیش از حد از هم دور شوند، بازیکن دوم به عقب برگردانده می‌شود.

### موارد مشترک بین دو بازیکن

- گوی‌های قرمز، ارتقاها، سلاح‌ها و جادو مشترک هستند؛ خرید بازیکن اول برای هر دو اعمال می‌شود.
- سلامتی و جادویی که از صندوق‌ها و گوی‌ها به دست می‌آید، به هر دو بازیکن تعلق می‌گیرد.
- بازیکنان نمی‌توانند به یکدیگر آسیب بزنند.

### زمین‌گیر شدن

- با تمام شدن سلامتی، بازیکن نمی‌میرد و زمین‌گیر می‌شود. همراه او ۲۰ ثانیه فرصت دارد احیایش کند؛ بازیکن با یک‌چهارم سلامتی برمی‌گردد.
- اگر زمان تمام شود یا هر دو بازیکن هم‌زمان زمین‌گیر شوند، مرگ عادی بازی اتفاق می‌افتد و هر دو از چک‌پوینت شروع می‌کنند.

### باس‌ها و فرمان‌های دکمه‌ای

- هر بازیکن می‌تواند باس را گیج کند. هرکدام با Circle باس را بگیرد، وارد مرحله فشردن دکمه‌ها می‌شود و همان بازیکن باید آن را انجام دهد.
- درها، اهرم‌ها، صندوق‌ها و نقاط ذخیره برای هر دو بازیکن کار می‌کنند. عبور از در یا ورود به منطقه جدید، هر دو را با هم منتقل می‌کند.

### موارد اضافه

- ویدئوهای از پیش رندرشده را می‌توان با فشردن یک دکمه رد کرد.
- یک خط اعتبار با متن YT : PERSIANGAME_FA پایین صفحه نمایش داده می‌شود.

## محدودیت‌ها و مشکلات شناخته‌شده

### هنوز آزمایش نشده

- بیشتر بخش‌های بازی. آزمایش‌ها عمدتاً روی بخش ابتدایی کشتی و هیدرا و مبارزه پایانی با Ares انجام شده‌اند. مراحل بعدی، معماها و بخش‌های اسکریپت‌شده به‌طور کامل در حالت دونفره آزمایش نشده‌اند. احتمال مشکلات وجود دارد؛ دکمه Select بازیکن دوم بسیاری از گیرکردن‌ها را حل می‌کند. مرتب ذخیره کنید.
- نسخه‌های قابل‌حمل PCSX2 و نسخه‌های قدیمی‌تر از ۲٫۰.

### مشکلات شناخته‌شده

- در بعضی وضعیت‌های توقف، دشمنان ممکن است برای مدت کوتاهی به حرکت ادامه دهند.
- هنگام ذخیره یا تعویض سلاح توسط بازی، بازیکن دوم چند ثانیه ناپدید و سپس دوباره ظاهر می‌شود.
- با نمایش نوار سلامتی باس، نوارهای بازیکن دوم پایین می‌روند؛ ممکن است در برخی باس‌ها کمی روی هم بیفتند.
- برای نمایش راهنمای دکمه‌ها، درها و گرفتن باس، بازی آخرین بازیکنی را که یک دکمه عمل (مانند حمله یا گرفتن) زده، بازیکن فعال در نظر می‌گیرد. اگر راهنمای دکمه ظاهر نشد، ابتدا یک دکمه حمله بزنید.
- ذخیره‌های سریع قدیمی (ساخته‌شده پیش از نصب یا با نسخه قدیمی مود) درست کار نمی‌کنند. از مموری‌کارت بارگذاری کنید.

### محدودیت‌ها

- هر دو بازیکن روی یک کامپیوتر و یک صفحه بازی می‌کنند؛ بازی آنلاین وجود ندارد.
- برای تشخیص دو شخصیت، بازیکن دوم زره Ares را می‌پوشد. لباس‌های دیگر برای بازیکن دوم قابل‌اعتماد نیستند و لباس‌های جایزه ممکن است مانع گرفتن دشمن یا استفاده از درها شوند؛ اگر چنین شد گزارش دهید.
- منوها، توقف و ذخیره بازی در اختیار بازیکن اول هستند.
- فقط ویندوز و فقط دیسک آمریکایی SCUS-97399 با فرمت ISO معمولی پشتیبانی می‌شود.
- مود از طریق PINE با PCSX2 ارتباط برقرار می‌کند؛ PINE هم‌زمان فقط در اختیار یک برنامه است. ابزارهای دیگری که از PINE استفاده می‌کنند نمی‌توانند هم‌زمان اجرا شوند.

## رفع اشکال

| پیامی که می‌بینید | راه‌حل |
|---|---|
| بازیکن دوم ظاهر نمی‌شود و پنجره مشکی پیام “cannot talk to PCSX2” می‌دهد. | PINE خاموش است. در PCSX2 به Settings → Advanced → PINE Settings بروید و آن را روی درگاه ۲۸۰۱۱ فعال کنید. اگر Advanced را نمی‌بینید، از Tools → Show Advanced Settings آن را فعال کنید. سپس PCSX2 را دوباره اجرا کنید. |
| پنجره مشکی پیام “NEW two-player code is ready…” می‌دهد یا بازی کمی پس از بارگذاری کرش می‌کند. | چیت‌ها یا حافظه ۱۲۸ مگابایتی برای بازی فعال نیست. روی بازی در فهرست PCSX2 راست‌کلیک و Properties را باز کنید. در بخش Cheats گزینه Enable Cheats و در Advanced گزینه Enable 128MB RAM را فعال کنید. PCSX2 را ببندید و با میانبر Play اجرا کنید. |
| پنجره پیام “waiting for gameplay” نشان می‌دهد. | در منوها، صفحه بارگذاری، میان‌پرده‌ها و هنگام توقف طبیعی است. پس از کنترل کراتوس ادامه پیدا می‌کند. |
| بازیکن دوم ظاهر می‌شود اما دسته دوم کار نمی‌کند. | دسته دوم در Controller Port 2 شبیه‌ساز نگاشت نشده است. از Settings → Controllers آن را تنظیم کنید. |
| پس از بارگذاری Save State رفتار بازی عجیب می‌شود. | ذخیره قدیمی است. از مموری‌کارت بارگذاری کنید و ذخیره جدید بسازید. |
| بازیکن دوم گیر کرده، سقوط کرده یا عقب مانده است. | دکمه Select دسته بازیکن دوم را دو بار فشار دهید (ادغام و سپس جدا شدن). |
| Install.bat اعلام می‌کند نسخه دیسک متفاوت است. | مود فقط با نسخه آمریکایی SCUS-97399 سازگار است (CRC در PCSX2 برابر D6385328). |
| مسیر PCSX2، فایل ISO یا پوشه مود را جابه‌جا کرده‌اید. | Install.bat را دوباره اجرا کنید. |
| مشکل دیگری رخ داده است. | در بخش Issues صفحه GitHub پروژه گزارش دهید. آخرین پیام پنجره مشکی، نسخه PCSX2 و محل وقوع مشکل در بازی را بنویسید. |

## حذف مود

PCSX2 را ببندید، در پوشه مود روی Uninstall.bat دوبار کلیک کنید و سپس پوشه مود را حذف کنید. این کار فایل چیت، میانبر دسکتاپ و اجراکننده را حذف و تنظیمات PCSX2 مربوط به این بازی را بازیابی می‌کند.

### حذف دستی

1. فایل SCUS-97399_D6385328.pnach را از پوشه cheats در PCSX2 (معمولاً Documents\PCSX2\cheats) حذف کنید. اگر نسخه .before-coop-mod کنار آن وجود دارد، آن را به نام اصلی برگردانید.
2. پوشه مود و میانبر دسکتاپ را حذف کنید.
3. اختیاری: در پوشه gamesettings مربوط به PCSX2، فایل SCUS-97399_D6385328.ini را با نسخه پشتیبان .before-coop-mod جایگزین کنید.

اکنون بازی را مثل همیشه از PCSX2 اجرا کنید؛ بازی دوباره تک‌نفره است. ذخیره‌های مموری‌کارت شما همان ذخیره‌های عادی بازی هستند.

## حمایت مالی از پرشین گیم

حمایت کنید تا بتوانیم مودها و تجربه‌های دونفره بیشتری بسازیم و پروژه‌های تازه‌ای منتشر کنیم.

**برای حامیان داخل ایران** — از طریق درگاه پرداخت ریالی زیر می‌توانید از پروژه حمایت کنید: [Daramet](https://daramet.com/Persiangame_fa)

**برای حامیان خارج از ایران** — برای حمایت، تتر (USDT) را فقط از طریق شبکه BNB Smart Chain (BEP20) ارسال کنید.

```
0x3d93400557BA2816dA5413F4469E8377D3D881e3
```

> **USDT · BEP20** — مهم: هنگام انتقال، شبکه BEP20 / BNB Smart Chain را انتخاب کنید. از شبکه‌های ERC20، TRC20 یا شبکه‌های دیگر استفاده نکنید. انتقال در شبکه اشتباه ممکن است باعث از دست رفتن دارایی شود.

### ما را دنبال کنید

برای دیدن پروژه‌ها، خبرهای تازه و انتشار مودهای جدید، همراه ما باشید.

[تلگرام](https://t.me/persiangame_fa) · [یوتیوب](https://youtube.com/@persiangame_fa?si=4eA6dyX9777HWrjk) · [اینستاگرام](https://www.instagram.com/persiangame.fa?igsh=MWdqYWF0bWx3Z2o1OA==)

از حمایت شما از توسعه مستقل بازی‌ها و فارسی‌سازی آن‌ها سپاسگزاریم.

## درباره مود

این یک مود هواداری و غیرتجاری است و وابستگی، تأیید یا حمایت رسمی از سوی Sony Interactive Entertainment یا Santa Monica Studio ندارد. God of War علامت تجاری Sony Interactive Entertainment است. مود هیچ‌یک از فایل‌های بازی را شامل نمی‌شود؛ به نسخه شخصی خودتان نیاز دارد و وصله را روی رایانه شما می‌سازد.

</div>

---

<a id="العربية"></a>
<div dir="rtl" align="right">

# العربية

> إله الحرب • نمط اللعب الثنائي — *لاعبان، أسطورة واحدة*

كراتوس ثانٍ باستخدام وحدة تحكم ثانية، للعبة God of War على PlayStation 2 عبر محاكي PCSX2.

## التثبيت والإعداد

### المتطلبات

تحتاج إلى نسختك الخاصة من العنصرين التاليين؛ لا يتضمنهما التعديل.

- محاكي PCSX2 الإصدار 2.0 أو أحدث، مثبت ويعمل مع BIOS. أكمل الإعداد الأولي للمحاكي قبل تثبيت التعديل.
- نسخة God of War الأمريكية بصيغة صورة قرص ISO عادية. الرقم التسلسلي المطلوب: SCUS-97399. المناطق الأخرى وإصدارات Greatest Hits ذات البرنامج المختلف غير مدعومة.

1. فك ضغط مجلد التعديل في مكان دائم، وليس داخل ملف ZIP أو مجلد تنوي حذفه.
2. أغلق PCSX2.
3. انقر مرتين على Install.bat. إذا لم يكن Python مثبتاً، وافق على تثبيته ثم شغّل Install.bat مرة أخرى.
4. في معالج التثبيت، حدد pcsx2-qt.exe وملف ISO الخاص باللعبة ثم اضغط Install.
5. في PCSX2، أعد إعداد وحدة التحكم الثانية: Settings → Controllers → Controller Port 2. اختر DualShock 2 واضبط الأزرار؛ يعمل Automatic Mapping مع معظم وحدات التحكم.

> **التغييرات التي يجريها المثبّت**  
> لهذه اللعبة: يتم تفعيل الغش وخيار ذاكرة 128MB. وعلى مستوى PCSX2: يتم تفعيل اتصال PINE على المنفذ 28011. تُحفظ نسخ احتياطية من ملفات الإعدادات المعدلة باللاحقة .before-coop-mod. كما يُضاف الملف SCUS-97399_D6385328.pnach إلى مجلد cheats. لا يتم تعديل ملف ISO أو ملفات الحفظ على بطاقة الذاكرة.

## بدء اللعبة

1. انقر مرتين على Play God of War Co-op.bat أو اختصار سطح المكتب. يفتح PCSX2 مع اللعبة وتظهر نافذة سوداء صغيرة خاصة بالتعديل. اتركها مفتوحة.
2. حمّل ملف الحفظ من بطاقة الذاكرة أو ابدأ لعبة جديدة.
3. بعد ثوانٍ قليلة من قدرتك على تحريك كراتوس، يظهر اللاعب الثاني بجانبه. تعرض نافذة التعديل الرسالة “two players active”.

> ⚠️ **حالات الحفظ السريع**  
> حالات الحفظ التي أُنشئت قبل تثبيت التعديل أو بإصدار أقدم منه لن تعمل بشكل صحيح. حمّل اللعبة أولاً من بطاقة الذاكرة؛ أما حالات الحفظ التي تنشئها بعد ذلك فتعمل بصورة طبيعية.

## أدوات التحكم

يستخدم كلا اللاعبين أدوات التحكم المعتادة في God of War. هذه هي الإضافات.

| اللاعب | الزر | الوظيفة |
|---|---|---|
| اللاعب الثاني | `Select` | تشغيل وإيقاف وضع الدمج (تجريبي): يدخل اللاعب الثاني في اللاعب الأول ويختفي من الشاشة، وتظهر خوذة على رأس اللاعب الأول للدلالة على ذلك. عند الضغط مرة أخرى يعود اللاعب الثاني بجانب اللاعب الأول. إذا علق اللاعب الثاني أو تخلّف، اضغط Select مرتين. |
| أي لاعب | اضغط باستمرار على Circle بجوار الشريك الساقط | إنعاش الشريك. يستغرق ثانيتين؛ يظهر عداد النسبة المئوية بينما ينحني اللاعب المساعد ويواصل الضغط. |
| اللاعب الأول | `Start` / `Select` | للإيقاف وفتح قائمة التطوير كالمعتاد. يتحكم اللاعب الأول بالقوائم. |

## طريقة اللعب

### العرض على الشاشة

- يظهر شريطا الصحة والسحر للاعب الثاني بشكل معكوس في أعلى اليمين، وخوذة الغضب الخاصة به في أسفل اليسار، وينزلان للأسفل عند ظهور شريط صحة الزعيم.
- إذا خرج أحد اللاعبين من الشاشة، تظهر علامة P1 أو P2 عند الحافة في اتجاهه.
- تتبع الكاميرا النقطة الواقعة بين اللاعبين. إذا ابتعدا كثيراً، يُعاد اللاعب الثاني إلى الخلف.

### الأمور المشتركة بين اللاعبين

- الكرات الحمراء والترقيات والأسلحة والسحر مشتركة؛ ما يشتريه اللاعب الأول يحصل عليه كلاهما.
- الصحة والسحر اللذان يتم جمعهما من الصناديق والكرات يذهبان إلى كلا اللاعبين.
- لا يستطيع اللاعبان إيذاء بعضهما.

### السقوط

- عندما تنفد صحة اللاعب يصبح ساقطاً وليس ميتاً. أمام شريكه 20 ثانية لإنعاشه؛ ويعود بربع صحته.
- إذا انتهى الوقت أو سقط اللاعبان معاً، تحدث الوفاة بالطريقة المعتادة ويعود كلاهما إلى نقطة الحفظ.

### الزعماء وأوامر الأزرار

- يمكن لأي لاعب إرباك الزعيم. ويمكن لأي منهما الإمساك به باستخدام Circle لبدء تسلسل الأزرار؛ واللاعب الذي يمسكه هو من ينفذ التسلسل.
- تعمل الأبواب والرافعات والصناديق ونقاط الحفظ لكلا اللاعبين. وعند عبور باب أو دخول منطقة جديدة ينتقل اللاعبان معاً.

### إضافات

- يمكن تخطي مقاطع الفيديو المعالجة مسبقاً بالضغط على زر.
- يظهر سطر اعتماد YT : PERSIANGAME_FA أسفل الشاشة.

## المشكلات والقيود المعروفة

### لم تُختبر بعد

- معظم أجزاء اللعبة. ركز الاختبار أساساً على بداية السفينة/الهيدرا والمعركة النهائية ضد Ares. لم تُختبر المراحل اللاحقة والألغاز والمقاطع المبرمجة بالكامل في اللعب الثنائي. توقع بعض المشكلات؛ زر Select لدى اللاعب الثاني يحل كثيراً من حالات التعليق. احفظ تقدمك باستمرار.
- نسخ PCSX2 المحمولة والإصدارات الأقدم من 2.0.

### مشكلات معروفة

- قد تستمر الأعداء في الحركة لفترة قصيرة في بعض حالات الإيقاف المؤقت.
- يختفي اللاعب الثاني لبضع ثوانٍ أثناء الحفظ أو عند تبديل اللعبة للأسلحة، ثم يعود.
- تنخفض أشرطة صحة اللاعب الثاني عند ظهور شريط صحة الزعيم؛ وقد تتداخل قليلاً مع الشريط لدى بعض الزعماء.
- بالنسبة إلى تلميحات الأزرار والأبواب والإمساك بالزعماء، تعتبر اللعبة آخر من ضغط زر إجراء هو اللاعب النشط. إذا لم يظهر التلميح، اضغط زر هجوم أولاً.
- حالات الحفظ القديمة، التي أُنشئت قبل التثبيت أو بإصدار أقدم من التعديل، لا تعمل بشكل صحيح. حمّل اللعبة من بطاقة الذاكرة.

### القيود

- يلعب كلا اللاعبَين على جهاز كمبيوتر واحد وشاشة واحدة. لا يوجد لعب عبر الإنترنت.
- يرتدي اللاعب الثاني درع Ares للتمييز بين الشخصيتين. الأزياء الأخرى للاعب الثاني لا تعمل بشكل موثوق، وقد تمنع الأزياء الإضافية الإمساك بالأعداء أو استخدام الأبواب؛ يرجى الإبلاغ إن حدث ذلك.
- القوائم والإيقاف والحفظ من اختصاص اللاعب الأول.
- Windows فقط؛ وقرص الولايات المتحدة SCUS-97399 بصيغة ISO عادية فقط.
- يتواصل التعديل مع PCSX2 عبر PINE، الذي يخدم برنامجاً واحداً في كل مرة. لا يمكن تشغيل أدوات أخرى تستخدم PINE بالتزامن معه.

## استكشاف الأخطاء وإصلاحها

| ما الذي يظهر؟ | الحل |
|---|---|
| لا يظهر اللاعب الثاني وتعرض النافذة السوداء “cannot talk to PCSX2”. | PINE معطل. في PCSX2 انتقل إلى Settings → Advanced → PINE Settings وفعّله على المنفذ 28011. إذا لم يظهر Advanced، فعّل Tools → Show Advanced Settings. ثم أعد تشغيل PCSX2. |
| تعرض النافذة السوداء “NEW two-player code is ready…” أو تتعطل اللعبة بعد التحميل بوقت قصير. | الغش أو ذاكرة 128MB معطلة لهذه اللعبة. انقر بزر الفأرة الأيمن على اللعبة في PCSX2 واختر Properties. ضمن Cheats فعّل Enable Cheats، وضمن Advanced فعّل Enable 128MB RAM. أغلق PCSX2 وشغّله باستخدام اختصار Play. |
| تعرض النافذة “waiting for gameplay”. | هذا طبيعي في القوائم وشاشات التحميل والمشاهد السينمائية وأثناء الإيقاف المؤقت. يتابع العمل عندما تتمكن من التحكم بكراتوس. |
| يظهر اللاعب الثاني لكن وحدة التحكم الثانية لا تعمل. | لم يتم ضبط Controller Port 2 في PCSX2. اضبطه من Settings → Controllers. |
| تتصرف اللعبة بشكل غريب بعد تحميل حالة حفظ سريع. | إنها حالة قديمة. حمّل اللعبة من بطاقة الذاكرة وأنشئ حالة جديدة. |
| اللاعب الثاني عالق أو سقط أو تأخر. | اضغط Select في يد اللاعب الثاني مرتين (دمج ثم فصل). |
| يقول Install.bat إن إصدار القرص مختلف. | يدعم التعديل برنامج النسخة الأمريكية SCUS-97399 فقط (قيمة CRC في PCSX2 هي D6385328). |
| قمت بنقل PCSX2 أو ملف ISO أو مجلد التعديل. | شغّل Install.bat مرة أخرى. |
| حدثت مشكلة أخرى. | أبلغ عنها في صفحة Issues على GitHub الخاصة بالمشروع. أرفق آخر رسالة ظهرت في النافذة السوداء وإصدار PCSX2 والمرحلة التي حدثت فيها المشكلة. |

## إزالة التعديل

أغلق PCSX2، وانقر مرتين على Uninstall.bat داخل مجلد التعديل، ثم احذف المجلد. سيزيل ملف الغش واختصار سطح المكتب ومشغّل اللعبة، ويعيد إعدادات PCSX2 الخاصة بهذه اللعبة.

### الإزالة اليدوية

1. احذف SCUS-97399_D6385328.pnach من مجلد cheats في PCSX2 (عادةً Documents\PCSX2\cheats). إذا وُجدت نسخة .before-coop-mod بجانبه، فأعد تسميتها إلى الاسم الأصلي.
2. احذف مجلد التعديل واختصار سطح المكتب.
3. اختياري: في مجلد gamesettings الخاص بـ PCSX2، استبدل SCUS-97399_D6385328.ini بنسخته الاحتياطية .before-coop-mod.

شغّل اللعبة من PCSX2 كالمعتاد وستعود إلى اللعب الفردي. تبقى ملفات الحفظ على بطاقة الذاكرة كما هي.

## ادعم Persian Game

ادعمونا لنتمكن من صنع المزيد من التعديلات وإضافة تجارب لعب جديدة وإطلاق مشاريع أخرى.

**للداعمين داخل إيران** — يمكنكم دعم المشروع عبر بوابة الدفع الإيرانية التالية: [Daramet](https://daramet.com/Persiangame_fa)

**للداعمين من خارج إيران** — للتبرع بعملة USDT، أرسلها عبر شبكة BNB Smart Chain (BEP20) فقط.

```
0x3d93400557BA2816dA5413F4469E8377D3D881e3
```

> **USDT · BEP20** — تنبيه مهم: اختر شبكة BEP20 / BNB Smart Chain فقط. لا تستخدم ERC20 أو TRC20 أو أي شبكة أخرى. قد يؤدي الإرسال عبر شبكة خاطئة إلى فقدان الأموال.

### تابعونا

تابعونا للاطلاع على مشاريعنا وآخر الأخبار والتعديلات الجديدة.

[تيليجرام](https://t.me/persiangame_fa) · [يوتيوب](https://youtube.com/@persiangame_fa?si=4eA6dyX9777HWrjk) · [إنستغرام](https://www.instagram.com/persiangame.fa?igsh=MWdqYWF0bWx3Z2o1OA==)

شكراً لدعمكم تطوير الألعاب وتعريبها بشكل مستقل.

## حول هذا التعديل

هذا تعديل جماهيري غير تجاري. لا يرتبط بشركة Sony Interactive Entertainment أو Santa Monica Studio ولا يحظى بتأييدهما أو رعايتهما. God of War علامة تجارية لشركة Sony Interactive Entertainment. لا يتضمن التعديل أي ملفات من اللعبة؛ بل يتطلب نسختك الخاصة وينشئ التصحيح على جهاز الكمبيوتر لديك.

</div>

---

Fan-made co-op guide • Windows / PCSX2 • God of War (SCUS-97399)
