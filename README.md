![SmartTube Patches](assets/xsmarttube.jpeg)

# SmartTube Patches (`doroved-patch`)

Набор патчей и автоматизированная сборка **SmartTube** с подменой TLS SNI на `www.google.com` для доменов YouTube и `dns.google`, встроенным **TCP disorder** для прямых подключений к GGC (`*.googlevideo.com`, `*.c.youtube.com`), **Google DoH / Cloudflare DoH** с каскадным DNS-фолбэком, коротким таймаутом TLS для `*.googlevideo.com`, кликабельными таймкодами в комментариях и автообновлением.

> Исходный проект: [yuliskov/SmartTube](https://github.com/yuliskov/SmartTube)

---

## Что делают патчи

1. **Кастомный TLS SNI (`www.google.com`)** для доменов YouTube и Google DoH (остальные домены не затрагиваются):
   - `youtu.be`, `youtube.com`, `*.youtube.com`
   - `*.googlevideo.com`
   - `*.ytimg.com`, `*.ggpht.com`, `yt3.googleusercontent.com`, `lh*.googleusercontent.com`
   - `youtubei.googleapis.com`
   - `dns.google` (для шифрованных DoH-запросов к Google DNS)
   - Проверка цепочки доверия сертификатов сохранена (`CustomSniHostnameVerifier` проверяет сертификат на совпадение с исходным хостом или `www.google.com`).
   - Покрыты все сетевые стеки приложения: **OkHttp** (API, Retrofit, ExoPlayer, Lounge), **HttpsURLConnection** (Glide для обложек/аватарок, `DefaultHttpDataSource`), корректно работает на Android 10+ (делегирование ALPN `getApplicationProtocol`).
2. **Встроенный TCP disorder для прямых подключений к GGC (`*.googlevideo.com`, `*.c.youtube.com`):**
   - `DisorderSocket` (без рута, через `ConscryptEngineSocket` и `Os.setsockoptInt`) включает `TCP_NODELAY`, режет TLS `ClientHello` посередине фейкового SNI `www.google.com`, отправляет первую часть с `TTL=1`, ждёт `20 мс`, восстанавливает исходный `TTL` и отправляет остаток — это обходит DPI-блокировку TLS на серверах GGC без прокси и VPN.
   - Автоматически отключается, если в настройках задан прокси (чтобы не слать пакеты с `TTL=1` на прокси-сервер).
3. **Google DoH по умолчанию, Cloudflare DNS/DoH и каскадный DNS-фолбэк:**
   - В **Настройки → Общие → Сеть → Предпочитаемый DNS** добавлены **Google DoH** (`https://dns.google/dns-query`, `8.8.8.8`/`8.8.4.4`, с подменой SNI на `www.google.com`), **Cloudflare DoH** (`https://cloudflare-dns.com/dns-query`, `1.1.1.1`/`1.0.0.1`, без подмены SNI) и **Cloudflare DNS** (`1.1.1.1`/`1.0.0.1`).
   - По умолчанию выбран **Google DoH** (IPv4-приоритет, без запросов на открытый UDP/53).
   - **Каскадный фолбэк по всем DNS:** если выбранный DNS не отвечает (таймаут 2 сек), приложение автоматически пробует остальные варианты по очереди (например: `Google DoH → Cloudflare DoH → Google DNS → Cloudflare DNS → Системный DNS`), не сбрасывая выбранную настройку.
   - Исправлен баг стокового SmartTube, когда автофикс при ошибке DNS принудительно откатывал настройку обратно на `IPv4 DNS` или обычный `Google DNS`.
   - Если все DNS недоступны, вместо сырого стектрейса показывается понятное локализованное сообщение (RU / UK / EN) с техническими подробностями в скобках.
4. **Таймаут 5 секунд для `*.googlevideo.com` и `*.c.youtube.com`:**
   - На TCP-подключение и TLS-хендшейк к `*.googlevideo.com` и `*.c.youtube.com` выставлен таймаут `5000 мс` (после успешного хендшейка исходный таймаут сокета восстанавливается). Заблокированные/зависшие узлы CDN быстро сбрасываются, а медленные прокси успевают установить соединение.
5. **Выборочное проксирование YouTube и улучшения окна настроек прокси:**
   - В окне **Настройки прокси-сервера** добавлена опция **«Проксировать только YouTube»** (включена по умолчанию, в одной строке с выбором `HTTP(S) / SOCKS`): через прокси идут только `*.googlevideo.com`, `*.c.youtube.com`, `www.youtube.com` и `youtubei.googleapis.com` (через динамический `ProxySelector` без глобального `socksProxyHost`), а обложки (`ytimg.com`, `ggpht.com`, `googleusercontent.com`), DoH, SponsorBlock, ReturnYouTubeDislike и обновления идут строго напрямую.
   - При смене прокси пулы соединений OkHttp сбрасываются в фоновом потоке, кнопка **«Тест»** всегда проверяет указанный прокси напрямую, а `SabrLiveHeadFetcher` поддерживает до 5 редиректов (10 сек) для стабильной работы прямых эфиров через зарубежные прокси.
   - Клавиатура больше не открывается автоматически при листании полей ввода прокси пультом (открывается только по **OK**), переход Вверх/Вниз между полями срабатывает с одного нажатия с установкой курсора в конец строки.
   - Добавлена кнопка **«Очистить»** рядом с **«Тест»**, а лог проверки прокси полностью помещается в окне без прокрутки.
6. **Фиксация движка на `OkHttp`:**
   - Cronet отключён в пользу `OkHttp` (нативный BoringSSL в Cronet обходит Java `SSLSocketFactory`).
   - При ошибке `"Unable to connect to"` движок не уходит на `Default`, а сбрасывает кэш форматов, чтобы YouTube выдал другой поддомен `*.googlevideo.com`.
7. **Оптимизация списка клиентов воспроизведения:**
   - В `FormatInfoWrapper` динамически оставлены только клиенты `TV` и `TV_SAMSUNG` — оба поддерживают авторизацию, обеспечивают быстрое переключение и работу прямых эфиров (DASH).
8. **Версионирование патчей (`PATCH_VERSION`) и автообновление:**
   - Используется сквозная версия патча (`v1`, `v2`, ...), отображаемая в разделе **Настройки → О приложении** (`by doroved-patch v<N>`).
   - `versionCode` вычисляется по формуле `upstreamVersionCode * 1000 + patchVersion`, чтобы обновления патча корректно ставились поверх без конфликта с будущими релизами SmartTube.
   - Встроенная проверка обновлений (`update_urls.xml`) переведена на `stable.json` этого репозитория — новые версии патча и SmartTube приходят прямо на ТВ.
9. **Автоочистка кэша при обновлении:**
   - При смене `versionCode` приложение автоматически очищает свой `cacheDir` (старый кэш JS-плеера / `poToken`), не затрагивая аккаунт, подписки и настройки.
10. **Кликабельные таймкоды в комментариях с подсветкой текущего эпизода:**
   - При нажатии **OK** на комментарий (или ответ) с временными метками (`M:SS`, `MM:SS`, `H:MM:SS`) открывается список таймкодов (с пунктом ответов вверху, если они есть) для мгновенной перемотки видео без закрытия меню. Если в комментарии только один таймкод и нет ответов — перемотка срабатывает сразу.
   - Текущий играющий эпизод выделяется **пульсирующей красной точкой `●`** и жирным шрифтом, при открытии списка фокус пульта сразу прыгает на активную строку, а при воспроизведении выделение динамически переходит на следующий таймкод без сброса фокуса.

---

## Решение проблем

- **Не работает SponsorBlock (не пропускает рекламу/интеграции):**
  основной сервер `sponsor.ajay.app` работает через Cloudflare и может блокироваться провайдером. Включите в приложении **Настройки → SponsorBlock → Использовать альтернативный сервер** (`api.sponsor.ajay.app`, прямой сервер без Cloudflare) и перезапустите приложение.
- **Некоторые видео периодически не запускаются в разное время суток (блокировка GGC провайдером):**
  встроенный TCP disorder (`TTL=1` split посередине SNI) уже обходит большинство DPI-блокировок TLS на серверах GGC без прокси и VPN. Если же провайдер полностью блокирует IP-адреса `*.googlevideo.com`, включите встроенный прокси (**Настройки → Общие → Сеть → Веб-прокси**, рекомендуется `SOCKS5`) с включённой галочкой **«Проксировать только YouTube»** — через прокси пойдут только видеопотоки и API YouTube, а обложки, DoH, SponsorBlock и обновления останутся напрямую (при включённом прокси disorder автоматически отключается). Благодаря фейковому SNI `www.google.com` подходит даже РФ VPS (или зарубежный VPS).
- **Ошибка «Не удалось обработать пакет.» при автообновлении приложения:**
  обычно возникает из-за нехватки свободного места на ТВ или обрыва загрузки APK с GitHub Releases (`objects.githubusercontent.com`). Освободите ~200 МБ памяти на ТВ, очистите кэш SmartTube и повторите обновление; если провайдер режет загрузку с GitHub — скачайте `*_universal.apk` из раздела Releases вручную.
- **Ошибка `403` или `PoToken error` после обновления или восстановления бэкапа:**
  откройте настройки Android TV → **Приложения → SmartTube** → **Остановить (Принудительно остановить)** → **Очистить кэш**, затем запустите приложение снова.
- **Первый запуск видео после чистой установки или очистки кэша может занять чуть больше времени (до 5–10 секунд):**
  это нормально — SmartTube один раз прогревает JS-плеер YouTube и генерирует `PoToken`. Все последующие видео запускаются за 1–2 секунды.

---

## Установка APK на Android TV

1. Скачайте нужный APK из раздела **[Releases](../../releases)**:
   - `*_universal.apk` — подходит для любых устройств (ARMv7 + ARM64 + x86).
   - `*_armeabi-v7a.apk` — большинство Android TV и приставок (32-bit).
   - `*_arm64-v8a.apk` — 64-битные устройства (Nvidia Shield и др.).
2. Если ранее был установлен официальный SmartTube Stable (`org.smarttube.stable`), его нужно удалить один раз из-за разной подписи (при желании предварительно сделайте бэкап настроек в приложении).
3. Все последующие релизы из этого репозитория подписываются одним и тем же ключом и устанавливаются поверх без удаления настроек.

---

## Структура репозитория

- `01-sharedmodules-custom-sni.patch` — патч для подмодуля `SharedModules` (`CustomSni*`, `DisorderSocket`, `OkHttpCommons`, `OkHttpManager`, `ProxyAuthenticator`, `GlobalPreferences`, `PublicDnsResolver`, юнит-тесты `CustomSniTest`).
- `02-mediaservicecore-custom-sni.patch` — патч для подмодуля `MediaServiceCore` (`LoungeService`, `FormatInfoWrapper`).
- `03-smarttube-custom-sni.patch` — патч для основного репозитория `SmartTube` (`MainApplication`, `ExoMediaSourceFactory`, `SabrLiveHeadFetcher`, `Utils`, `ErrorFixerController`, `CommentsController`, `GeneralSettingsPresenter`, `PlayerTweaksData`, `ProxyManager`, `WebProxyDialog`, `AppDialog*`, `CategoryEmptyError`, `About*`, `strings.xml`, `update_urls.xml`, `build.gradle`).
- `PATCH_VERSION` — текущая сквозная версия патча (целое число `1..999`).
- `PATCH_CHANGELOG.json` — описания изменений по версиям патча для `stable.json` и релизов.
- `stable.json` — манифест автообновлений (обновляется автоматически в CI).
- `apply_custom_sni.sh` — скрипт применения всех 3 патчей.
- `build_release.sh` — локальный скрипт прогона тестов и сборки подписанных APK.
- `.github/workflows/build.yml` — GitHub Actions workflow для автоматической проверки новых тегов SmartTube, сборки релизов и обновления `stable.json`.

---

## Локальная сборка

Требования: **JDK 17** (Gradle 7.5 / R8 несовместимы с JDK 21+) и Android SDK.

```bash
# 1. Клонировать нужный тег SmartTube с подмодулями
VERSION=32.97
git clone --depth 1 --branch "$VERSION" --recurse-submodules --shallow-submodules \
  https://github.com/yuliskov/SmartTube.git ../SmartTube

# 2. Применить патчи
./apply_custom_sni.sh ../SmartTube

# 3. Подготовить keystore.properties (с вашим ключом подписи) и собрать APK
./build_release.sh ../SmartTube
```

---

## Настройка GitHub Actions

Для автоматической сборки релизов добавьте в **Settings → Secrets and variables → Actions** следующие секреты:
- `KEYSTORE_BASE64` — ваш `.keystore`, закодированный в base64 (`base64 -w 0 release.keystore` на Linux или `base64 -i release.keystore` на macOS)
- `KEYSTORE_PASSWORD` — пароль хранилища
- `KEY_ALIAS` — алиас ключа
- `KEY_PASSWORD` — пароль ключа
