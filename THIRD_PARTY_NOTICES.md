# Сторонние компоненты MagicTube 0.2.0-b359

Перечни получены из индексов самого APK. Они описывают состав поставки и не предоставляют лицензию на авторский код или товарные знаки. Полные тексты лицензий и уведомлений поставляются с приложением.

В `assets/licenses/` также находятся `YouTube-js-MIT.txt`, `googlevideo-MIT.txt`, `ibm-plex-OFL.txt`, `lucide-LICENSE.txt`, `vot-js-MIT.txt`.
В `assets/native-licenses/` отдельно указаны Go и Android NDK. Название транспортного компонента в сборке — MagicCore 0.2.0-alpha.2.

OkHttp включает данные [Public Suffix List](https://publicsuffix.org/list/public_suffix_list.dat), на которые распространяется [MPL 2.0](https://www.mozilla.org/en-US/MPL/2.0/). См. также `okhttp3/internal/publicsuffix/NOTICE` и `assets/jvm-licenses/MPL-2.0.txt` в APK.

## SponsorBlock

SponsorBlock segment data
Source: https://sponsor.ajay.app/
Copyright: Ajay Ramachandran and the SponsorBlock contributors.
Database/API license: Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International.
https://creativecommons.org/licenses/by-nc-sa/4.0/
https://github.com/ajayyy/SponsorBlock/wiki/Database-and-API-License

MagicTube reads segments through the public hash-prefix API. Local filtering and
merging of time ranges are used for playback; no segment submissions or votes are sent.

## Android и JVM

В APK см. `assets/jvm-licenses/`.

| Компонент | Версия | Лицензия или файл уведомления |
|---|---|---|
| androidx.activity:activity-compose | 1.10.1 | Apache-2.0 |
| androidx.activity:activity-ktx | 1.10.1 | Apache-2.0 |
| androidx.activity:activity | 1.10.1 | Apache-2.0 |
| androidx.annotation:annotation-experimental | 1.4.1 | Apache-2.0 |
| androidx.annotation:annotation-jvm | 1.9.1 | Apache-2.0 |
| androidx.arch.core:core-common | 2.2.0 | Apache-2.0 |
| androidx.arch.core:core-runtime | 2.2.0 | Apache-2.0 |
| androidx.autofill:autofill | 1.0.0 | Apache-2.0 |
| androidx.collection:collection-jvm | 1.5.0 | Apache-2.0 |
| androidx.collection:collection-ktx | 1.5.0 | Apache-2.0 |
| androidx.compose.animation:animation-android | 1.11.4 | Apache-2.0 |
| androidx.compose.animation:animation-core-android | 1.11.4 | Apache-2.0 |
| androidx.compose.foundation:foundation-android | 1.11.4 | Apache-2.0 |
| androidx.compose.foundation:foundation-layout-android | 1.11.4 | Apache-2.0 |
| androidx.compose.material3:material3-android | 1.4.0 | Apache-2.0 |
| androidx.compose.material:material-ripple-android | 1.11.4 | Apache-2.0 |
| androidx.compose.runtime:runtime-android | 1.11.4 | Apache-2.0 |
| androidx.compose.runtime:runtime-annotation-android | 1.11.4 | Apache-2.0 |
| androidx.compose.runtime:runtime-retain-android | 1.11.4 | Apache-2.0 |
| androidx.compose.runtime:runtime-saveable-android | 1.11.4 | Apache-2.0 |
| androidx.compose.ui:ui-android | 1.11.4 | Apache-2.0 |
| androidx.compose.ui:ui-geometry-android | 1.11.4 | Apache-2.0 |
| androidx.compose.ui:ui-graphics-android | 1.11.4 | Apache-2.0 |
| androidx.compose.ui:ui-text-android | 1.11.4 | Apache-2.0 |
| androidx.compose.ui:ui-unit-android | 1.11.4 | Apache-2.0 |
| androidx.compose.ui:ui-util-android | 1.11.4 | Apache-2.0 |
| androidx.concurrent:concurrent-futures | 1.2.0 | Apache-2.0 |
| androidx.core:core-ktx | 1.16.0 | Apache-2.0 |
| androidx.core:core-viewtree | 1.0.0 | Apache-2.0 |
| androidx.core:core | 1.16.0 | Apache-2.0 |
| androidx.core:core | 1.16.0 | Apache-2.0 |
| androidx.customview:customview-poolingcontainer | 1.0.0 | Apache-2.0 |
| androidx.customview:customview | 1.0.0 | Apache-2.0 |
| androidx.documentfile:documentfile | 1.0.0 | Apache-2.0 |
| androidx.dynamicanimation:dynamicanimation | 1.0.0 | Apache-2.0 |
| androidx.emoji2:emoji2 | 1.4.0 | Apache-2.0 |
| androidx.exifinterface:exifinterface | 1.3.6 | Apache-2.0 |
| androidx.graphics:graphics-path | 1.0.1 | Apache-2.0 |
| androidx.interpolator:interpolator | 1.0.0 | Apache-2.0 |
| androidx.legacy:legacy-support-core-utils | 1.0.0 | Apache-2.0 |
| androidx.lifecycle:lifecycle-common-java8 | 2.9.4 | Apache-2.0 |
| androidx.lifecycle:lifecycle-common-jvm | 2.9.4 | Apache-2.0 |
| androidx.lifecycle:lifecycle-livedata-core-ktx | 2.9.4 | Apache-2.0 |
| androidx.lifecycle:lifecycle-livedata-core | 2.9.4 | Apache-2.0 |
| androidx.lifecycle:lifecycle-livedata | 2.9.4 | Apache-2.0 |
| androidx.lifecycle:lifecycle-process | 2.9.4 | Apache-2.0 |
| androidx.lifecycle:lifecycle-runtime-android | 2.9.4 | Apache-2.0 |
| androidx.lifecycle:lifecycle-runtime-compose-android | 2.9.4 | Apache-2.0 |
| androidx.lifecycle:lifecycle-runtime-ktx-android | 2.9.4 | Apache-2.0 |
| androidx.lifecycle:lifecycle-service | 2.9.4 | Apache-2.0 |
| androidx.lifecycle:lifecycle-viewmodel-android | 2.9.4 | Apache-2.0 |
| androidx.lifecycle:lifecycle-viewmodel-ktx | 2.9.4 | Apache-2.0 |
| androidx.lifecycle:lifecycle-viewmodel-savedstate-android | 2.9.4 | Apache-2.0 |
| androidx.lifecycle:lifecycle-viewmodel | 2.9.4 | Apache-2.0 |
| androidx.loader:loader | 1.0.0 | Apache-2.0 |
| androidx.localbroadcastmanager:localbroadcastmanager | 1.0.0 | Apache-2.0 |
| androidx.media3:media3-common | 1.11.1 | Apache-2.0 |
| androidx.media3:media3-container | 1.11.1 | Apache-2.0 |
| androidx.media3:media3-database | 1.11.1 | Apache-2.0 |
| androidx.media3:media3-datasource | 1.11.1 | Apache-2.0 |
| androidx.media3:media3-decoder | 1.11.1 | Apache-2.0 |
| androidx.media3:media3-effect | 1.11.1 | Apache-2.0 |
| androidx.media3:media3-exoplayer-dash | 1.11.1 | Apache-2.0 |
| androidx.media3:media3-exoplayer-hls | 1.11.1 | Apache-2.0 |
| androidx.media3:media3-exoplayer | 1.11.1 | Apache-2.0 |
| androidx.media3:media3-extractor | 1.11.1 | Apache-2.0 |
| androidx.media3:media3-inspector-frame | 1.11.1 | Apache-2.0 |
| androidx.media3:media3-session | 1.11.1 | Apache-2.0 |
| androidx.media3:media3-ui | 1.11.1 | Apache-2.0 |
| androidx.media:media | 1.7.0 | Apache-2.0 |
| androidx.print:print | 1.0.0 | Apache-2.0 |
| androidx.profileinstaller:profileinstaller | 1.4.0 | Apache-2.0 |
| androidx.recyclerview:recyclerview | 1.3.0 | Apache-2.0 |
| androidx.savedstate:savedstate-android | 1.3.2 | Apache-2.0 |
| androidx.savedstate:savedstate-compose-android | 1.3.2 | Apache-2.0 |
| androidx.savedstate:savedstate-ktx | 1.3.2 | Apache-2.0 |
| androidx.startup:startup-runtime | 1.1.1 | Apache-2.0 |
| androidx.tracing:tracing | 1.2.0 | Apache-2.0 |
| androidx.transition:transition | 1.6.0 | Apache-2.0 |
| androidx.versionedparcelable:versionedparcelable | 1.1.1 | Apache-2.0 |
| androidx.webkit:webkit | 1.13.0 | Apache-2.0 |
| androidx.window:window-core-android | 1.5.0 | Apache-2.0 |
| androidx.window:window | 1.5.0 | Apache-2.0 |
| com.google.code.gson:gson | 2.13.2 | Apache-2.0 |
| com.google.errorprone:error_prone_annotations | 2.50.0 | Apache-2.0 |
| com.google.guava:failureaccess | 1.0.3 | Apache-2.0 |
| com.google.guava:guava | 33.7.2-android | Apache-2.0 |
| com.google.guava:listenablefuture | 9999.0-empty-to-avoid-conflict-with-guava | Apache-2.0 |
| com.google.j2objc:j2objc-annotations | 3.1 | Apache-2.0 |
| com.google.zxing:core | 3.5.3 | Apache-2.0 |
| com.squareup.okhttp3:okhttp | 4.12.0 | Apache-2.0 |
| com.squareup.okio:okio-jvm | 3.6.0 | Apache-2.0 |
| org.jetbrains.kotlin:kotlin-stdlib-jdk7 | 1.9.10 | Apache-2.0 |
| org.jetbrains.kotlin:kotlin-stdlib-jdk8 | 1.9.10 | Apache-2.0 |
| org.jetbrains.kotlin:kotlin-stdlib | 2.2.21 | Apache-2.0 |
| org.jetbrains.kotlinx:kotlinx-coroutines-android | 1.9.0 | Apache-2.0 |
| org.jetbrains.kotlinx:kotlinx-coroutines-core-jvm | 1.9.0 | Apache-2.0 |
| org.jetbrains.kotlinx:kotlinx-coroutines-guava | 1.9.0 | Apache-2.0 |
| org.jetbrains.kotlinx:kotlinx-serialization-core-jvm | 1.7.3 | Apache-2.0 |
| org.jetbrains:annotations | 23.0.0 | Apache-2.0 |
| org.jspecify:jspecify | 1.0.1 | Apache-2.0 |

## Нативные компоненты

В APK см. `assets/native-licenses/`.

| Компонент | Версия | Лицензия или файл уведомления |
|---|---|---|
| github.com/andybalholm/brotli | v1.2.7 | github.com_andybalholm_brotli@v1.2.7.txt |
| github.com/coder/websocket | v1.8.14 | github.com_coder_websocket@v1.8.14.txt |
| github.com/google/btree | v1.1.2 | github.com_google_btree@v1.1.2.txt |
| github.com/klauspost/compress | v1.20.2 | github.com_klauspost_compress@v1.20.2.txt |
| github.com/klauspost/cpuid/v2 | v2.0.12 | github.com_klauspost_cpuid_v2@v2.0.12.txt |
| github.com/metacubex/utls | v1.8.7 | github.com_metacubex_utls@v1.8.7.txt |
| github.com/quic-go/qpack | v0.6.0 | github.com_quic-go_qpack@v0.6.0.txt |
| github.com/refraction-networking/utls | v1.8.2 | github.com_refraction-networking_utls@v1.8.2.txt |
| github.com/sagernet/quic-go | v0.61.0-sing-box-mod.12 | github.com_sagernet_quic-go@v0.61.0-sing-box-mod.12.txt |
| github.com/zeebo/blake3 | v0.2.4 | github.com_zeebo_blake3@v0.2.4.txt |
| golang.org/x/crypto | v0.60.0 | golang.org_x_crypto@v0.60.0.txt |
| golang.org/x/exp | v0.0.0-20240904232852-e7e105dedf7e | golang.org_x_exp@v0.0.0-20240904232852-e7e105dedf7e.txt |
| golang.org/x/net | v0.64.0 | golang.org_x_net@v0.64.0.txt |
| golang.org/x/sys | v0.50.0 | golang.org_x_sys@v0.50.0.txt |
| golang.org/x/text | v0.44.0 | golang.org_x_text@v0.44.0.txt |
| golang.org/x/time | v0.7.0 | golang.org_x_time@v0.7.0.txt |
| golang.zx2c4.com/wireguard | v0.0.0-20261024220952-b3bc704ef0ee | golang.zx2c4.com_wireguard@v0.0.0-20261024220952-b3bc704ef0ee.txt |
| gvisor.dev/gvisor | v0.0.0-20250503011706-39ed1f5ac29c | gvisor.dev_gvisor@v0.0.0-20250503011706-39ed1f5ac29c.txt |
| quickjs-ng | v0.18.0 | quickjs-ng@v0.18.0.txt |

## DOM

В APK см. `assets/licenses/native-dom/`.

| Компонент | Версия | Лицензия или файл уведомления |
|---|---|---|
| linkedom | 0.18.12 | ISC |
| boolbase | 1.0.0 | ISC |
| css-select | 5.1.0 | BSD-2-Clause |
| css-what | 8.1.0 | BSD-2-Clause |
| cssom | 0.5.0 | MIT |
| dom-serializer | 2.0.0 | MIT |
| domelementtype | 2.3.0 | BSD-2-Clause |
| domhandler | 5.0.3 | BSD-2-Clause |
| domutils | 3.2.2 | BSD-2-Clause |
| entities | 4.5.0 | BSD-2-Clause |
| html-escaper | 3.0.3 | MIT |
| htmlparser2 | 10.0.0 | MIT |
| entities | 6.0.0 | BSD-2-Clause |
| nth-check | 2.1.1 | BSD-2-Clause |
| uhyphen | 0.2.0 | ISC |
