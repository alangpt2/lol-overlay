# LoL Overlay

Stats, match analysis, live scouting, a coach and an in-game overlay for **League of Legends** and **VALORANT**.
A free fan project for Windows 10/11 (64-bit).

### [⬇ Download the latest version](https://github.com/alangpt2/lol-overlay/releases/latest)

Pick `LoL-Overlay-Setup-<version>.exe` under **Assets**. This repository only hosts the releases; the app updates itself from here.

## What's new in 2.0
- **A new look for each game:** dark navy with a red accent for VALORANT, dark with a gold accent for League. Sharp, minimal, out of the way.
- **Matches:** the whole match after it ends: scoreboard, rounds (buy types, your kills and damage, who killed you), duels, what cost rounds and what went well.
  League: both teams' scoreboard and your lane matchup at 10 and 15 minutes.
- **Store (VALORANT):** your wallet, featured bundle, today's offers and the Night Market. Read only; it never buys anything.
- **Profile:** RR chart, acts, agents, maps and kills by weapon; League gets win-rate trend, KDA per game and per-role charts.
- **Tab overlay 2.0:** rank, peak, recent K/D, HS%, win rate, each player's rifle skin, parties, round history and your session.
  It sits higher on screen and only takes the room it needs.
- **Team skins (VALORANT):** a new tab, and the first thing F8 shows in a match. Pick a player and any of the 21 guns: the skin turns
  on a big 3D stage with its name below. One click copies a "drop me that one?" line for a teammate, or a compliment for an enemy.
  You paste it into the game chat yourself.
- **Architect's 3D look:** blueprint grid, turning models, 3D entrances. It only moves while the window is in front (in the in-game panel,
  only while the game shows a cursor), so it never costs you frames while you play. Settings → Motion & 3D turns it off.
- Coach findings, agent / map tips and match analysis in all 15 languages.
- The in-game assistant is now optional and off by default (Settings → In-game assistant).

## Install
1. Run `LoL-Overlay-Setup-<version>.exe`.
2. Pick your language (15 languages, can be changed later) and click **Install**. It installs for your Windows user only, no admin rights needed.

**"Windows protected your PC"?** The installer isn't code-signed, so SmartScreen warns about it: click **More info → Run anyway**.
If Smart App Control blocks it, it can't run on that PC. Please don't turn Windows security off for this app.

## Updates
New versions download in the background, Windows shows a notification, and the update installs when you close the app
(tray icon → Quit), or right away with **Restart now**. Settings → Updates: check by hand or switch automatic updates off.
Every update is signed and checked before it is installed.

On 1.3.0? You get 2.0 automatically. Coming from 1.2.0 or older? Install the latest version once; after that it keeps itself up to date.

## Use
- **F8** outside a game opens / closes the app window. In a game (match, agent select, VALORANT menus) it opens the in-game panel
  on top of the game, no alt-tab. **Shift+F8** always opens the app window.
- Hold **Tab** in a game: ranks, peak rank, recent K/D, HS%, win rate and parties right under the scoreboard.
- Play in **Borderless** (LoL) or **Windowed Fullscreen** (VALORANT). Windows doesn't let any overlay draw over exclusive fullscreen.

## Is it safe / allowed?
It only reads data that the League / Riot client already exposes on your own PC (the local client APIs and Riot's Live Client Data API).
It never injects into the game, reads game memory or the screen, shows enemy positions, or plays for you. The in-game overlay is a plain
transparent window on top of the game; it only checks whether Tab is held and never presses keys, clicks or types in the chat.
Players who hide their name in VALORANT stay hidden. VALORANT's client API isn't an official public API, so use the tool at your own risk.

---

## Türkçe

League of Legends ve VALORANT için istatistik, maç analizi, canlı rakip analizi, koç ve oyun içi overlay. Ücretsiz bir hayran projesi, Windows 10/11 (64-bit).

**[⬇ Son sürümü indir](https://github.com/alangpt2/lol-overlay/releases/latest)**: **Assets** altındaki `LoL-Overlay-Setup-<sürüm>.exe` dosyası.

**2.0'da yeni:** oyuna göre yeni görünüm (VALORANT'ta lacivert-kırmızı, League'de koyu-altın), maç sonu analizi (**Maçlar**), VALORANT **Mağaza**
(cüzdan, paket, günün teklifleri, Gece Pazarı; sadece okur), yenilenen **Profil** ve Tab overlay 2.0 (artık daha yukarıda).
**Takım kaplamaları:** yeni sekme, oyunda F8'in ilk görünümü. Oyuncu seç, silah seç (21 silah): kaplama büyük bir 3D sahnede döner, adı altında
yazar; tek tıkla "bana da at" ya da övgü cümlesi kopyalanır, sohbete sen yapıştırırsın. Mimari 3D görünüm: çizim ızgarası, dönen maketler,
3D girişler; sadece pencere öndeyken (oyunda sadece imleç varken) hareket eder, FPS'i yemez, Ayarlar → Hareket ve 3D ile kapanır.
Koç ve ipuçları artık 15 dilde. Oyun içi asistan isteğe bağlı ve varsayılan olarak kapalı.

- **Kurulum:** dosyayı çalıştır, dilini seç, Kur'a bas. Sadece senin Windows kullanıcına kurulur, yönetici izni gerekmez.
- **"Windows bilgisayarınızı korudu"** çıkarsa: kurulum imzalı değil, **Ek bilgi → Yine de çalıştır**. Akıllı Uygulama Denetimi engellerse
  o bilgisayarda çalışmaz; bu uygulama için Windows güvenliğini kapatma.
- **Güncellemeler:** yeni sürüm arka planda iner, bildirim gelir, uygulamayı kapattığında (tepsi simgesi → Çıkış) kendiliğinden kurulur;
  **Şimdi yeniden başlat** ile hemen de kurabilirsin. Ayarlar → Güncellemeler'den elle denetleyebilir ya da kapatabilirsin.
  Her güncelleme imzalı ve kurulmadan önce doğrulanır. 1.3.0 kullanıyorsan 2.0 kendiliğinden gelir; 1.2.0 veya daha eskisini kullanıyorsan
  son sürümü bir kez kur, sonrası otomatik.
- **Kullanım:** oyun dışında F8 uygulama penceresini açar; oyunda F8 oyun içi paneli oyunun üstünde açar (alt-tab yok). Oyunda Tab'a
  basılı tut: rank, zirve, son K/D, HS%, kazanma oranı ve gruplar skor tablosunun altında. Oyunu Kenarlıksız / Pencereli Tam Ekran modunda oyna.
- **Güvenli mi?** Sadece Riot client'ın senin bilgisayarında zaten açtığı verileri okur. Oyuna bir şey enjekte etmez, hafızayı ya da ekranı
  okumaz, düşman konumu göstermez, senin yerine oynamaz, sohbete bir şey yazmaz. VALORANT client API'si resmi bir API değil, kullanım riski sana ait.

---

LoL Overlay isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in
producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.
