# PER. — Online Okey

**Dört kişi. Bir masa.** Tarayıcıda, kurulum gerektirmeden oynanan çok oyunculu Klasik Okey ve 101 Okey.

### [▶ Hemen oyna — okey.thread-dev.workers.dev](https://okey.thread-dev.workers.dev/)

![PER. ana sayfa](images/lobby.png)

## Öne çıkanlar

- **İki oyun türü:** Klasik Okey ve 101 Okey. 101'de düz veya katlamalı, bireysel veya eşli oyun, el sayısı, kural profili ve el içi cezalar masa kurulurken seçilir.
- **Gerçek zamanlı çok oyunculu:** Arkadaşlarınızı davet bağlantısıyla çağırın. Masalar açık, özel veya şifreli olabilir.
- **Akıllı botlar:** Boş koltuklara farklı zorluk ve oyun tarzlarında botlar oturtulabilir. Botlar yalnızca kendi ıstakasını ve masada herkesin görebildiği bilgileri kullanır.
- **Adil ve güvenli oyun:** Bütün kurallar sunucuda doğrulanır. Her oyuncu yalnızca kendi taşlarını görür ve sıra dışı ya da eski hamleler reddedilir.
- **45 saniyelik tur süresi:** Süre dolunca sunucu oyuncu yerine hamle yapar, böylece masa kimseyi beklemez.
- **Kopmaya dayanıklı:** Bağlantısı kopan oyuncu kaldığı yerden devam eder. Masa durumu her hamlede kalıcı olarak kaydedilir.
- **Gerçekçi ıstaka:** Taşlar sürüklenir, fırlatılır ve çevrilir. Dokunmatik ekranlarda ve klavyeyle de oynanabilir.
- **Türkçe ve İngilizce** arayüz.

## Ekran görüntüleri

| Klasik Okey | 101 Okey |
|---|---|
| ![Klasik Okey masası](images/classic-table.png) | ![101 Okey masası](images/okey101-table.png) |

| Bekleme odası | Telefon |
|---|---|
| ![Bekleme odası ve botlar](images/waiting-room.png) | <img src="images/mobile-table.png" alt="Telefonda oyun" width="300"> |

## Teknolojiler

| Katman | Kullanılanlar |
|---|---|
| Arayüz | React 19, TypeScript, Vite, Tailwind CSS, Zustand |
| Sunucu | Cloudflare Workers, Durable Objects (SQLite), WebSocket Hibernation |
| Doğrulama | Zod ile tip güvenli mesaj protokolü |
| Test | Vitest birim testleri, dört tarayıcılı Playwright senaryoları |

## Kaynak kodu

Bu proje **kapalı kaynaktır**. Kaynak kodu gizli bir depoda tutulur ve bu sayfada yer almaz. İş birliği veya erişim talepleri için GitHub profilim üzerinden iletişime geçebilirsiniz.

© 2026 PER. Okey. Tüm hakları saklıdır.

---

<sub>English: PER. is a real-time, four-player Classic Okey and 101 Okey game played in the browser, with server-validated rules, bots, a 45-second turn clock and mobile support. [Play now](https://okey.thread-dev.workers.dev/). The source code is private. All rights reserved.</sub>
