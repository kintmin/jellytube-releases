# Open Source Licenses

Open source components included in the JellyTube app (Android, iOS) and JellyTube File Share (Windows, macOS), and their licenses.

## Engines and Data

| Name | Used for | License | Notice |
|---|---|---|---|
| Mozilla translations (inference) | Lyrics translation engine (Android) | MPL-2.0 | Built from unmodified source. The source is available at [commit 69c16b73](https://github.com/mozilla/translations/tree/69c16b73f5e907466799d79e14b8df2241479c41/inference). |
| Marian | Inside the translation engine | MIT | Copyright (c) 2016 Marcin Junczys-Dowmunt, the University of Edinburgh, Adam Mickiewicz University |
| SentencePiece | Inside the translation engine | Apache-2.0 | Copyright Google Inc. |
| ssplit-cpp | Inside the translation engine | Apache-2.0 | Copyright 2019 University of Edinburgh |
| PCRE2 | Inside the translation engine | BSD-3-Clause | Copyright (c) 1997-2021 University of Cambridge, Copyright (c) 2009-2021 Zoltan Herczeg |
| ruy | Inside the translation engine | Apache-2.0 | Copyright Google LLC |
| cpuinfo | Inside the translation engine | BSD-2-Clause | Copyright (c) 2019 Google LLC, Copyright (c) 2017-2018 Facebook Inc., Copyright (C) 2012-2017 Georgia Institute of Technology, Copyright (C) 2010-2012 Marat Dukhan |
| simd_utils | Inside the translation engine | BSD-2-Clause | Copyright (c) 2019, JishinMaster |
| ONNX Runtime 1.30.0 | Karaoke pitch detection | MIT | Copyright (c) Microsoft Corporation. Notices for its bundled components are in [ThirdPartyNotices](https://github.com/microsoft/onnxruntime/blob/v1.30.0/ThirdPartyNotices.txt). |
| RMVPE pitch estimation model | Karaoke pitch detection | MIT, Apache-2.0 | Weights: rmvpe.pt by RVC-Project (MIT). Architecture: RMVPE (Apache-2.0). Converted to ORT format and quantized to int8. |
| IPADIC | Japanese lyrics readings | IPADIC | See the full text below. |
| Sentry Cocoa | Crash reporting (iOS) | MIT | Copyright (c) 2015 Sentry |

## Kotlin and Java Libraries

| Name | Version | License | Copyright holders | Included in |
|---|---|---|---|---|
| [Accompanist Drawable Painter library](https://github.com/google/accompanist/)<br>`com.google.accompanist:accompanist-drawablepainter` | 0.37.3 | Apache-2.0 | Google | Android |
| [Activity](https://developer.android.com/jetpack/androidx/releases/activity#1.13.0)<br>`androidx.activity:activity` | 1.13.0 | Apache-2.0 | The Android Open Source Project | Android |
| [Activity Compose](https://developer.android.com/jetpack/androidx/releases/activity#1.13.0)<br>`androidx.activity:activity-compose` | 1.13.0 | Apache-2.0 | The Android Open Source Project | Android |
| [Activity Kotlin Extensions](https://developer.android.com/jetpack/androidx/releases/activity#1.13.0)<br>`androidx.activity:activity-ktx` | 1.13.0 | Apache-2.0 | The Android Open Source Project | Android |
| [Android App Startup Runtime](https://developer.android.com/jetpack/androidx/releases/startup#1.1.1)<br>`androidx.startup:startup-runtime` | 1.1.1 | Apache-2.0 | The Android Open Source Project | Android |
| [Android Arch-Common](https://developer.android.com/jetpack/androidx/releases/arch-core#2.2.0)<br>`androidx.arch.core:core-common` | 2.2.0 | Apache-2.0 | The Android Open Source Project | Android, iOS, Desktop |
| [Android Arch-Runtime](https://developer.android.com/jetpack/androidx/releases/arch-core#2.2.0)<br>`androidx.arch.core:core-runtime` | 2.2.0 | Apache-2.0 | The Android Open Source Project | Android |
| [Android Graphics Path](https://developer.android.com/jetpack/androidx/releases/graphics#1.0.1)<br>`androidx.graphics:graphics-path` | 1.0.1 | Apache-2.0 | The Android Open Source Project | Android |
| [Android Resource Inspection - Annotations](https://developer.android.com/jetpack/androidx/releases/resourceinspection#1.0.1)<br>`androidx.resourceinspection:resourceinspection-annotation` | 1.0.1 | Apache-2.0 | The Android Open Source Project | Android |
| [AndroidX Autofill](https://developer.android.com/jetpack/androidx)<br>`androidx.autofill:autofill` | 1.0.0 | Apache-2.0 | The Android Open Source Project | Android |
| [androidx.core:core-viewtree](https://developer.android.com/jetpack/androidx/releases/core#1.0.0)<br>`androidx.core:core-viewtree` | 1.0.0 | Apache-2.0 | The Android Open Source Project | Android |
| [androidx.customview:poolingcontainer](https://developer.android.com/jetpack/androidx/releases/customview#1.0.0)<br>`androidx.customview:customview-poolingcontainer` | 1.0.0 | Apache-2.0 | The Android Open Source Project | Android |
| [Annotation](https://developer.android.com/jetpack/androidx/releases/annotation#1.10.0)<br>`androidx.annotation:annotation` | 1.10.0, 1.9.1 | Apache-2.0 | The Android Open Source Project | Android, iOS, Desktop |
| [Annotation](https://github.com/JetBrains/compose-jb)<br>`org.jetbrains.compose.annotation-internal:annotation` | 1.10.0, 1.9.1 | Apache-2.0 | Compose Multiplatform Team | Android, iOS, Desktop |
| [AppCompat](https://developer.android.com/jetpack/androidx/releases/appcompat#1.7.1)<br>`androidx.appcompat:appcompat` | 1.7.1 | Apache-2.0 | The Android Open Source Project | Android |
| [AppCompat Resources](https://developer.android.com/jetpack/androidx/releases/appcompat#1.7.1)<br>`androidx.appcompat:appcompat-resources` | 1.7.1 | Apache-2.0 | The Android Open Source Project | Android |
| [atomicfu](https://github.com/Kotlin/kotlinx.atomicfu)<br>`org.jetbrains.kotlinx:atomicfu` | 0.28.0 | Apache-2.0 | JetBrains Team | Android, iOS, Desktop |
| [Checker Qual](https://checkerframework.org/)<br>`org.checkerframework:checker-qual` | 3.43.0 | MIT | Michael Ernst, Suzanne Millstein | Android |
| [coil](https://github.com/coil-kt/coil)<br>`io.coil-kt.coil3:coil` | 3.5.0 | Apache-2.0 | Coil Contributors | Android, iOS |
| [coil-compose](https://github.com/coil-kt/coil)<br>`io.coil-kt.coil3:coil-compose` | 3.5.0 | Apache-2.0 | Coil Contributors | Android, iOS |
| [coil-compose-core](https://github.com/coil-kt/coil)<br>`io.coil-kt.coil3:coil-compose-core` | 3.5.0 | Apache-2.0 | Coil Contributors | Android, iOS |
| [coil-core](https://github.com/coil-kt/coil)<br>`io.coil-kt.coil3:coil-core` | 3.5.0 | Apache-2.0 | Coil Contributors | Android, iOS |
| [collections](https://developer.android.com/jetpack/androidx/releases/collection#1.6.0)<br>`androidx.collection:collection` | 1.5.0, 1.6.0 | Apache-2.0 | The Android Open Source Project | Android, iOS, Desktop |
| [collections](https://github.com/JetBrains/compose-jb)<br>`org.jetbrains.compose.collection-internal:collection` | 1.10.0, 1.9.1 | Apache-2.0 | Compose Multiplatform Team | Android, iOS, Desktop |
| [Collections Kotlin Extensions](https://developer.android.com/jetpack/androidx/releases/collection#1.6.0)<br>`androidx.collection:collection-ktx` | 1.6.0 | Apache-2.0 | The Android Open Source Project | Android |
| common<br>`com.google.mlkit:common` | 18.11.0 | [ML Kit Terms of Service](https://developers.google.com/ml-kit/terms) |  | Android |
| [Compose Animation](https://developer.android.com/jetpack/androidx/releases/compose-animation#1.12.1)<br>`androidx.compose.animation:animation` | 1.12.1 | Apache-2.0 | The Android Open Source Project | Android |
| [Compose Animation](https://github.com/JetBrains/compose-multiplatform)<br>`org.jetbrains.compose.animation:animation` | 1.12.2 | Apache-2.0 | Compose Multiplatform Team | Android, iOS, Desktop |
| [Compose Animation Core](https://developer.android.com/jetpack/androidx/releases/compose-animation#1.12.1)<br>`androidx.compose.animation:animation-core` | 1.12.1 | Apache-2.0 | The Android Open Source Project | Android |
| [Compose Animation Core](https://github.com/JetBrains/compose-multiplatform)<br>`org.jetbrains.compose.animation:animation-core` | 1.12.2 | Apache-2.0 | Compose Multiplatform Team | Android, iOS, Desktop |
| [Compose BackHandler](https://github.com/JetBrains/compose-multiplatform)<br>`org.jetbrains.compose.ui:ui-backhandler` | 1.12.2 | Apache-2.0 | Compose Multiplatform Team | Android, iOS, Desktop |
| [Compose Desktop](https://github.com/JetBrains/compose-multiplatform)<br>`org.jetbrains.compose.desktop:desktop` | 1.12.2 | Apache-2.0 | Compose Multiplatform Team | Desktop |
| [Compose Desktop](https://github.com/JetBrains/compose-multiplatform)<br>`org.jetbrains.compose.desktop:desktop-jvm-windows-x64` | 1.12.2 | Apache-2.0 | Compose Multiplatform Team | Desktop |
| [Compose Foundation](https://developer.android.com/jetpack/androidx/releases/compose-foundation#1.12.1)<br>`androidx.compose.foundation:foundation` | 1.12.1 | Apache-2.0 | The Android Open Source Project | Android |
| [Compose Foundation](https://github.com/JetBrains/compose-multiplatform)<br>`org.jetbrains.compose.foundation:foundation` | 1.12.2 | Apache-2.0 | Compose Multiplatform Team | Android, iOS, Desktop |
| [Compose Geometry](https://developer.android.com/jetpack/androidx/releases/compose-ui#1.12.1)<br>`androidx.compose.ui:ui-geometry` | 1.12.1 | Apache-2.0 | The Android Open Source Project | Android |
| [Compose Geometry](https://github.com/JetBrains/compose-multiplatform)<br>`org.jetbrains.compose.ui:ui-geometry` | 1.12.2 | Apache-2.0 | Compose Multiplatform Team | Android, iOS, Desktop |
| [Compose Graphics](https://developer.android.com/jetpack/androidx/releases/compose-ui#1.12.1)<br>`androidx.compose.ui:ui-graphics` | 1.12.1 | Apache-2.0 | The Android Open Source Project | Android |
| [Compose Graphics](https://github.com/JetBrains/compose-multiplatform)<br>`org.jetbrains.compose.ui:ui-graphics` | 1.12.2 | Apache-2.0 | Compose Multiplatform Team | Android, iOS, Desktop |
| [Compose Layouts](https://developer.android.com/jetpack/androidx/releases/compose-foundation#1.12.1)<br>`androidx.compose.foundation:foundation-layout` | 1.12.1 | Apache-2.0 | The Android Open Source Project | Android |
| [Compose Layouts](https://github.com/JetBrains/compose-multiplatform)<br>`org.jetbrains.compose.foundation:foundation-layout` | 1.12.2 | Apache-2.0 | Compose Multiplatform Team | Android, iOS, Desktop |
| [Compose Material Components](https://github.com/JetBrains/compose-multiplatform)<br>`org.jetbrains.compose.material:material` | 1.12.2 | Apache-2.0 | Compose Multiplatform Team | Desktop |
| [Compose Material Icons Core](https://developer.android.com/jetpack/androidx/releases/compose-material#1.7.6)<br>`androidx.compose.material:material-icons-core` | 1.7.6 | Apache-2.0 | The Android Open Source Project | Android |
| [Compose Material Icons Core](https://github.com/JetBrains/compose-jb)<br>`org.jetbrains.compose.material:material-icons-core` | 1.7.3 | Apache-2.0 | Compose Multiplatform Team | Android, iOS, Desktop |
| [Compose Material Icons Extended](https://developer.android.com/jetpack/androidx/releases/compose-material#1.7.6)<br>`androidx.compose.material:material-icons-extended` | 1.7.6 | Apache-2.0 | The Android Open Source Project | Android |
| [Compose Material Icons Extended](https://github.com/JetBrains/compose-jb)<br>`org.jetbrains.compose.material:material-icons-extended` | 1.7.3 | Apache-2.0 | Compose Multiplatform Team | Android, iOS, Desktop |
| [Compose Material Ripple](https://developer.android.com/jetpack/androidx/releases/compose-material#1.9.3)<br>`androidx.compose.material:material-ripple` | 1.9.3 | Apache-2.0 | The Android Open Source Project | Android |
| [Compose Material Ripple](https://github.com/JetBrains/compose-jb)<br>`org.jetbrains.compose.material:material-ripple` | 1.12.2, 1.9.1 | Apache-2.0 | Compose Multiplatform Team | Android, iOS, Desktop |
| [Compose Material3 Components](https://developer.android.com/jetpack/androidx/releases/compose-material3#1.4.0)<br>`androidx.compose.material3:material3` | 1.4.0 | Apache-2.0 | The Android Open Source Project | Android |
| [Compose Material3 Components](https://github.com/JetBrains/compose-jb)<br>`org.jetbrains.compose.material3:material3` | 1.9.0 | Apache-2.0 | Compose Multiplatform Team | Android, iOS, Desktop |
| [Compose Navigation](https://developer.android.com/jetpack/androidx/releases/navigation#2.10.0)<br>`androidx.navigation:navigation-compose` | 2.10.0 | Apache-2.0 | The Android Open Source Project | Android |
| [Compose Navigation](https://github.com/JetBrains/compose-multiplatform)<br>`org.jetbrains.androidx.navigation:navigation-compose` | 2.10.0 | Apache-2.0 | Compose Multiplatform Team | Android, iOS |
| [Compose Runtime](https://developer.android.com/jetpack/androidx/releases/compose-runtime#1.12.1)<br>`androidx.compose.runtime:runtime` | 1.12.1 | Apache-2.0 | The Android Open Source Project | Android, iOS, Desktop |
| [Compose Runtime](https://github.com/JetBrains/compose-multiplatform)<br>`org.jetbrains.compose.runtime:runtime` | 1.12.2 | Apache-2.0 | Compose Multiplatform Team | Android, iOS, Desktop |
| [Compose Runtime Annotation](https://developer.android.com/jetpack/androidx/releases/compose-runtime#1.12.1)<br>`androidx.compose.runtime:runtime-annotation` | 1.12.1 | Apache-2.0 | The Android Open Source Project | Android, iOS, Desktop |
| [Compose Runtime Retain](https://developer.android.com/jetpack/androidx/releases/compose-runtime#1.12.1)<br>`androidx.compose.runtime:runtime-retain` | 1.12.1 | Apache-2.0 | The Android Open Source Project | Android, iOS, Desktop |
| [Compose Saveable](https://developer.android.com/jetpack/androidx/releases/compose-runtime#1.12.1)<br>`androidx.compose.runtime:runtime-saveable` | 1.12.1 | Apache-2.0 | The Android Open Source Project | Android, iOS, Desktop |
| [Compose Saveable](https://github.com/JetBrains/compose-multiplatform)<br>`org.jetbrains.compose.runtime:runtime-saveable` | 1.12.2 | Apache-2.0 | Compose Multiplatform Team | Android, iOS, Desktop |
| [Compose UI](https://developer.android.com/jetpack/androidx/releases/compose-ui#1.12.1)<br>`androidx.compose.ui:ui` | 1.12.1 | Apache-2.0 | The Android Open Source Project | Android |
| [Compose UI](https://github.com/JetBrains/compose-multiplatform)<br>`org.jetbrains.compose.ui:ui` | 1.12.2 | Apache-2.0 | Compose Multiplatform Team | Android, iOS, Desktop |
| [Compose UI Preview Tooling](https://developer.android.com/jetpack/androidx/releases/compose-ui#1.12.1)<br>`androidx.compose.ui:ui-tooling-preview` | 1.12.1 | Apache-2.0 | The Android Open Source Project | Android |
| [Compose UI Preview Tooling](https://github.com/JetBrains/compose-multiplatform)<br>`org.jetbrains.compose.ui:ui-tooling-preview` | 1.12.2 | Apache-2.0 | Compose Multiplatform Team | Android, iOS, Desktop |
| [Compose UI Text](https://developer.android.com/jetpack/androidx/releases/compose-ui#1.12.1)<br>`androidx.compose.ui:ui-text` | 1.12.1 | Apache-2.0 | The Android Open Source Project | Android |
| [Compose UI Text](https://github.com/JetBrains/compose-multiplatform)<br>`org.jetbrains.compose.ui:ui-text` | 1.12.2 | Apache-2.0 | Compose Multiplatform Team | Android, iOS, Desktop |
| [Compose UIKit](https://github.com/JetBrains/compose-multiplatform)<br>`org.jetbrains.compose.ui:ui-uikit` | 1.12.2 | Apache-2.0 | Compose Multiplatform Team | iOS |
| [Compose Unit](https://developer.android.com/jetpack/androidx/releases/compose-ui#1.12.1)<br>`androidx.compose.ui:ui-unit` | 1.12.1 | Apache-2.0 | The Android Open Source Project | Android |
| [Compose Unit](https://github.com/JetBrains/compose-multiplatform)<br>`org.jetbrains.compose.ui:ui-unit` | 1.12.2 | Apache-2.0 | Compose Multiplatform Team | Android, iOS, Desktop |
| [Compose Util](https://developer.android.com/jetpack/androidx/releases/compose-ui#1.12.1)<br>`androidx.compose.ui:ui-util` | 1.12.1 | Apache-2.0 | The Android Open Source Project | Android |
| [Compose Util](https://github.com/JetBrains/compose-multiplatform)<br>`org.jetbrains.compose.ui:ui-util` | 1.12.2 | Apache-2.0 | Compose Multiplatform Team | Android, iOS, Desktop |
| [config](https://github.com/lightbend/config)<br>`com.typesafe:config` | 1.4.9 | Apache-2.0 | Havoc Pennington | Android |
| [Core](https://developer.android.com/jetpack/androidx/releases/core#1.18.0)<br>`androidx.core:core` | 1.18.0 | Apache-2.0 | The Android Open Source Project | Android |
| [Core Kotlin Extensions](https://developer.android.com/jetpack/androidx/releases/core#1.18.0)<br>`androidx.core:core-ktx` | 1.18.0 | Apache-2.0 | The Android Open Source Project | Android |
| [DataStore](https://developer.android.com/jetpack/androidx/releases/datastore#1.3.0)<br>`androidx.datastore:datastore` | 1.3.0 | Apache-2.0 | The Android Open Source Project | Android |
| [DataStore Core](https://developer.android.com/jetpack/androidx/releases/datastore#1.3.0)<br>`androidx.datastore:datastore-core` | 1.3.0 | Apache-2.0 | The Android Open Source Project | Android, iOS |
| [DataStore Core Okio](https://developer.android.com/jetpack/androidx/releases/datastore#1.3.0)<br>`androidx.datastore:datastore-core-okio` | 1.3.0 | Apache-2.0 | The Android Open Source Project | Android, iOS |
| [Emoji2](https://developer.android.com/jetpack/androidx/releases/emoji2#1.4.0)<br>`androidx.emoji2:emoji2` | 1.4.0 | Apache-2.0 | The Android Open Source Project | Android |
| [Emoji2 Views Helper](https://developer.android.com/jetpack/androidx/releases/emoji2#1.4.0)<br>`androidx.emoji2:emoji2-views-helper` | 1.4.0 | Apache-2.0 | The Android Open Source Project | Android |
| [epitaph](https://github.com/abovevacant/epitaph)<br>`com.abovevacant:epitaph` | 0.2.0 | MIT | Above Vacant | Android |
| [error-prone annotations](https://errorprone.info/error_prone_annotations)<br>`com.google.errorprone:error_prone_annotations` | 2.28.0 | Apache-2.0 | Eddie Aftandilian | Android |
| [ExifInterface](https://developer.android.com/jetpack/androidx/releases/exifinterface#1.4.2)<br>`androidx.exifinterface:exifinterface` | 1.4.2 | Apache-2.0 | The Android Open Source Project | Android |
| [Experimental annotation](https://developer.android.com/jetpack/androidx/releases/annotation#1.5.0)<br>`androidx.annotation:annotation-experimental` | 1.5.0 | Apache-2.0 | The Android Open Source Project | Android |
| [Experimental Compose Multiplatform tooling library API. This library provides the API required to declare @Preview composables in user apps.](https://github.com/JetBrains/compose-multiplatform)<br>`org.jetbrains.compose.components:components-ui-tooling-preview` | 1.12.2 | Apache-2.0 | Compose Multiplatform Team | Desktop |
| [FindBugs-jsr305](http://findbugs.sourceforge.net/)<br>`com.google.code.findbugs:jsr305` | 3.0.2 | Apache-2.0 |  | Android |
| firebase-annotations<br>`com.google.firebase:firebase-annotations` | 16.0.0 | Apache-2.0 |  | Android |
| firebase-components<br>`com.google.firebase:firebase-components` | 16.1.0 | Apache-2.0 |  | Android |
| firebase-encoders<br>`com.google.firebase:firebase-encoders` | 16.1.0 | Apache-2.0 |  | Android |
| firebase-encoders-json<br>`com.google.firebase:firebase-encoders-json` | 17.1.0 | Apache-2.0 |  | Android |
| [fragment](https://developer.android.com/jetpack/androidx/releases/fragment#1.8.9)<br>`androidx.fragment:fragment` | 1.8.9 | Apache-2.0 | The Android Open Source Project | Android |
| [Fragment Kotlin Extensions](https://developer.android.com/jetpack/androidx/releases/fragment#1.8.9)<br>`androidx.fragment:fragment-ktx` | 1.8.9 | Apache-2.0 | The Android Open Source Project | Android |
| [Futures](https://developer.android.com/jetpack/androidx/releases/concurrent#1.2.0)<br>`androidx.concurrent:concurrent-futures` | 1.2.0 | Apache-2.0 | The Android Open Source Project | Android |
| [Futures Kotlin Extensions](https://developer.android.com/jetpack/androidx/releases/concurrent#1.2.0)<br>`androidx.concurrent:concurrent-futures-ktx` | 1.2.0 | Apache-2.0 | The Android Open Source Project | Android |
| [Guava InternalFutureFailureAccess and InternalFutures](https://github.com/google/guava/failureaccess)<br>`com.google.guava:failureaccess` | 1.0.2 | Apache-2.0 | Kevin Bourrillion | Android |
| [Guava ListenableFuture only](https://github.com/google/guava/listenablefuture)<br>`com.google.guava:listenablefuture` | 9999.0-empty-to-avoid-conflict-with-guava | Apache-2.0 | Kevin Bourrillion | Android |
| [Guava: Google Core Libraries for Java](https://github.com/google/guava)<br>`com.google.guava:guava` | 33.3.1-android | Apache-2.0 | Kevin Bourrillion | Android |
| [hot-reload-annotations](https://github.com/JetBrains/compose-hot-reload)<br>`org.jetbrains.compose.hot-reload:hot-reload-annotations` | 1.2.0 | Apache-2.0 | JetBrains Team | Desktop |
| [hot-reload-core](https://github.com/JetBrains/compose-hot-reload)<br>`org.jetbrains.compose.hot-reload:hot-reload-core` | 1.2.0 | Apache-2.0 | JetBrains Team | Desktop |
| [hot-reload-devtools-api](https://github.com/JetBrains/compose-hot-reload)<br>`org.jetbrains.compose.hot-reload:hot-reload-devtools-api` | 1.2.0 | Apache-2.0 | JetBrains Team | Desktop |
| [hot-reload-orchestration](https://github.com/JetBrains/compose-hot-reload)<br>`org.jetbrains.compose.hot-reload:hot-reload-orchestration` | 1.2.0 | Apache-2.0 | JetBrains Team | Desktop |
| [hot-reload-runtime-api](https://github.com/JetBrains/compose-hot-reload)<br>`org.jetbrains.compose.hot-reload:hot-reload-runtime-api` | 1.2.0 | Apache-2.0 | JetBrains Team | Desktop |
| [hot-reload-runtime-jvm](https://github.com/JetBrains/compose-hot-reload)<br>`org.jetbrains.compose.hot-reload:hot-reload-runtime-jvm` | 1.2.0 | Apache-2.0 | JetBrains Team | Desktop |
| [J2ObjC Annotations](https://github.com/google/j2objc/)<br>`com.google.j2objc:j2objc-annotations` | 3.0.0 | Apache-2.0 | Tom Ball | Android |
| [javax.inject](http://code.google.com/p/atinject/)<br>`javax.inject:javax.inject` | 1 | Apache-2.0 |  | Android |
| [jbr-api](https://github.com/JetBrains/JetBrainsRuntimeApi)<br>`org.jetbrains.runtime:jbr-api` | 1.9.0 | Apache-2.0 | Nikita Gubarkov | Desktop |
| [JetBrains Java Annotations](https://github.com/JetBrains/java-annotations)<br>`org.jetbrains:annotations` | 23.0.0 | Apache-2.0 | JetBrains Team | Android, Desktop |
| [JmDNS](https://jmdns.org)<br>`org.jmdns:jmdns` | 3.6.4 | Apache-2.0 | Kai Kreuzer | Desktop |
| [JSpecify annotations](http://jspecify.org/)<br>`org.jspecify:jspecify` | 1.0.0 | Apache-2.0 | Kevin Bourrillion | Android, Desktop |
| [kaml](https://github.com/charleskorn/kaml)<br>`com.charleskorn.kaml:kaml` | 0.79.0 | Apache-2.0 | Charles Korn | Android, Desktop |
| [Koin](https://insert-koin.io/)<br>`io.insert-koin:koin-android` | 4.2.2 | Apache-2.0 | Arnaud Giuliani | Android |
| [Koin](https://insert-koin.io/)<br>`io.insert-koin:koin-androidx-workmanager` | 4.2.2 | Apache-2.0 | Arnaud Giuliani | Android |
| [Koin](https://insert-koin.io/)<br>`io.insert-koin:koin-compose` | 4.2.2 | Apache-2.0 | Arnaud Giuliani | Android, iOS |
| [Koin](https://insert-koin.io/)<br>`io.insert-koin:koin-compose-viewmodel` | 4.2.2 | Apache-2.0 | Arnaud Giuliani | Android, iOS |
| [Koin](https://insert-koin.io/)<br>`io.insert-koin:koin-compose-viewmodel-navigation` | 4.2.2 | Apache-2.0 | Arnaud Giuliani | Android, iOS |
| [Koin](https://insert-koin.io/)<br>`io.insert-koin:koin-core` | 4.2.2 | Apache-2.0 | Arnaud Giuliani | Android, iOS |
| [Koin](https://insert-koin.io/)<br>`io.insert-koin:koin-core-viewmodel` | 4.2.2 | Apache-2.0 | Arnaud Giuliani | Android, iOS |
| [Kotlin Reflect](https://kotlinlang.org/)<br>`org.jetbrains.kotlin:kotlin-reflect` | 2.3.21 | Apache-2.0 | Kotlin Team | Android, iOS |
| [Kotlin Stdlib](https://kotlinlang.org/)<br>`org.jetbrains.kotlin:kotlin-stdlib` | 2.4.20 | Apache-2.0 | Kotlin Team | Android, iOS, Desktop |
| [Kotlin Stdlib Common](https://kotlinlang.org/)<br>`org.jetbrains.kotlin:kotlin-stdlib-common` | 2.4.20 | Apache-2.0 | Kotlin Team | Android, iOS, Desktop |
| [Kotlin Stdlib Jdk7](https://kotlinlang.org/)<br>`org.jetbrains.kotlin:kotlin-stdlib-jdk7` | 1.9.24 | Apache-2.0 | Kotlin Team | Android |
| [Kotlin Stdlib Jdk8](https://kotlinlang.org/)<br>`org.jetbrains.kotlin:kotlin-stdlib-jdk8` | 1.9.24 | Apache-2.0 | Kotlin Team | Android |
| [kotlinx-browser](https://github.com/Kotlin/kotlinx-browser)<br>`org.jetbrains.kotlinx:kotlinx-browser` | 0.5.0 | Apache-2.0 | JetBrains Team | iOS |
| [kotlinx-coroutines-android](https://github.com/Kotlin/kotlinx.coroutines)<br>`org.jetbrains.kotlinx:kotlinx-coroutines-android` | 1.11.0 | Apache-2.0 | JetBrains Team | Android |
| [kotlinx-coroutines-bom](https://github.com/Kotlin/kotlinx.coroutines)<br>`org.jetbrains.kotlinx:kotlinx-coroutines-bom` | 1.11.0 | Apache-2.0 | JetBrains Team | Android, Desktop |
| [kotlinx-coroutines-core](https://github.com/Kotlin/kotlinx.coroutines)<br>`org.jetbrains.kotlinx:kotlinx-coroutines-core` | 1.11.0 | Apache-2.0 | JetBrains Team | Android, iOS, Desktop |
| [kotlinx-coroutines-guava](https://github.com/Kotlin/kotlinx.coroutines)<br>`org.jetbrains.kotlinx:kotlinx-coroutines-guava` | 1.11.0 | Apache-2.0 | JetBrains Team | Android |
| [kotlinx-coroutines-slf4j](https://github.com/Kotlin/kotlinx.coroutines)<br>`org.jetbrains.kotlinx:kotlinx-coroutines-slf4j` | 1.11.0 | Apache-2.0 | JetBrains Team | Android, Desktop |
| [kotlinx-datetime](https://github.com/Kotlin/kotlinx-datetime)<br>`org.jetbrains.kotlinx:kotlinx-datetime` | 0.8.0-0.6.x-compat | Apache-2.0 | JetBrains Team | Android, iOS, Desktop |
| [kotlinx-io-bytestring](https://github.com/Kotlin/kotlinx-io)<br>`org.jetbrains.kotlinx:kotlinx-io-bytestring` | 0.9.1 | Apache-2.0 | JetBrains Team | Android, iOS, Desktop |
| [kotlinx-io-core](https://github.com/Kotlin/kotlinx-io)<br>`org.jetbrains.kotlinx:kotlinx-io-core` | 0.9.1 | Apache-2.0 | JetBrains Team | Android, iOS, Desktop |
| [kotlinx-serialization-bom](https://github.com/Kotlin/kotlinx.serialization)<br>`org.jetbrains.kotlinx:kotlinx-serialization-bom` | 1.12.0 | Apache-2.0 | JetBrains Team | Android, Desktop |
| [kotlinx-serialization-core](https://github.com/Kotlin/kotlinx.serialization)<br>`org.jetbrains.kotlinx:kotlinx-serialization-core` | 1.12.0 | Apache-2.0 | JetBrains Team | Android, iOS, Desktop |
| [kotlinx-serialization-json](https://github.com/Kotlin/kotlinx.serialization)<br>`org.jetbrains.kotlinx:kotlinx-serialization-json` | 1.12.0 | Apache-2.0 | JetBrains Team | Android, iOS, Desktop |
| [kotlinx-serialization-json-io](https://github.com/Kotlin/kotlinx.serialization)<br>`org.jetbrains.kotlinx:kotlinx-serialization-json-io` | 1.11.0, 1.12.0 | Apache-2.0 | JetBrains Team | Android, iOS, Desktop |
| [kotlinx-serialization-protobuf](https://github.com/Kotlin/kotlinx.serialization)<br>`org.jetbrains.kotlinx:kotlinx-serialization-protobuf` | 1.7.3 | Apache-2.0 | JetBrains Team | iOS |
| [ktor-client-android](https://github.com/ktorio/ktor)<br>`io.ktor:ktor-client-android` | 3.6.1 | Apache-2.0 | Jetbrains Team | Android |
| [ktor-client-cio](https://github.com/ktorio/ktor)<br>`io.ktor:ktor-client-cio` | 3.6.1 | Apache-2.0 | Jetbrains Team | Android, Desktop |
| [ktor-client-content-negotiation](https://github.com/ktorio/ktor)<br>`io.ktor:ktor-client-content-negotiation` | 3.6.1 | Apache-2.0 | Jetbrains Team | Android, iOS, Desktop |
| [ktor-client-core](https://github.com/ktorio/ktor)<br>`io.ktor:ktor-client-core` | 3.6.1 | Apache-2.0 | Jetbrains Team | Android, iOS, Desktop |
| [ktor-client-darwin](https://github.com/ktorio/ktor)<br>`io.ktor:ktor-client-darwin` | 3.6.1 | Apache-2.0 | Jetbrains Team | iOS |
| [ktor-events](https://github.com/ktorio/ktor)<br>`io.ktor:ktor-events` | 3.6.1 | Apache-2.0 | Jetbrains Team | Android, iOS, Desktop |
| [ktor-http](https://github.com/ktorio/ktor)<br>`io.ktor:ktor-http` | 3.6.1 | Apache-2.0 | Jetbrains Team | Android, iOS, Desktop |
| [ktor-http-cio](https://github.com/ktorio/ktor)<br>`io.ktor:ktor-http-cio` | 3.6.1 | Apache-2.0 | Jetbrains Team | Android, iOS, Desktop |
| [ktor-io](https://github.com/ktorio/ktor)<br>`io.ktor:ktor-io` | 3.6.1 | Apache-2.0 | Jetbrains Team | Android, iOS, Desktop |
| [ktor-network](https://github.com/ktorio/ktor)<br>`io.ktor:ktor-network` | 3.6.1 | Apache-2.0 | Jetbrains Team | Android, iOS, Desktop |
| [ktor-network-tls](https://github.com/ktorio/ktor)<br>`io.ktor:ktor-network-tls` | 3.6.1 | Apache-2.0 | Jetbrains Team | Android, iOS, Desktop |
| [ktor-openapi-schema](https://github.com/ktorio/ktor)<br>`io.ktor:ktor-openapi-schema` | 3.6.1 | Apache-2.0 | Jetbrains Team | Android, iOS, Desktop |
| [ktor-serialization](https://github.com/ktorio/ktor)<br>`io.ktor:ktor-serialization` | 3.6.1 | Apache-2.0 | Jetbrains Team | Android, iOS, Desktop |
| [ktor-serialization-kotlinx](https://github.com/ktorio/ktor)<br>`io.ktor:ktor-serialization-kotlinx` | 3.6.1 | Apache-2.0 | Jetbrains Team | Android, iOS, Desktop |
| [ktor-serialization-kotlinx-json](https://github.com/ktorio/ktor)<br>`io.ktor:ktor-serialization-kotlinx-json` | 3.6.1 | Apache-2.0 | Jetbrains Team | Android, iOS, Desktop |
| [ktor-server-auth](https://github.com/ktorio/ktor)<br>`io.ktor:ktor-server-auth` | 3.6.1 | Apache-2.0 | Jetbrains Team | Android, iOS |
| [ktor-server-auth-api-key](https://github.com/ktorio/ktor)<br>`io.ktor:ktor-server-auth-api-key` | 3.6.1 | Apache-2.0 | Jetbrains Team | Android, iOS |
| [ktor-server-cio](https://github.com/ktorio/ktor)<br>`io.ktor:ktor-server-cio` | 3.6.1 | Apache-2.0 | Jetbrains Team | Android, iOS |
| [ktor-server-content-negotiation](https://github.com/ktorio/ktor)<br>`io.ktor:ktor-server-content-negotiation` | 3.6.1 | Apache-2.0 | Jetbrains Team | Android, iOS |
| [ktor-server-core](https://github.com/ktorio/ktor)<br>`io.ktor:ktor-server-core` | 3.6.1 | Apache-2.0 | Jetbrains Team | Android, iOS |
| [ktor-server-csrf](https://github.com/ktorio/ktor)<br>`io.ktor:ktor-server-csrf` | 3.6.1 | Apache-2.0 | Jetbrains Team | Android, iOS |
| [ktor-server-routing-openapi](https://github.com/ktorio/ktor)<br>`io.ktor:ktor-server-routing-openapi` | 3.6.1 | Apache-2.0 | Jetbrains Team | Android, iOS |
| [ktor-server-sessions](https://github.com/ktorio/ktor)<br>`io.ktor:ktor-server-sessions` | 3.6.1 | Apache-2.0 | Jetbrains Team | Android, iOS |
| [ktor-sse](https://github.com/ktorio/ktor)<br>`io.ktor:ktor-sse` | 3.6.1 | Apache-2.0 | Jetbrains Team | Android, iOS, Desktop |
| [ktor-utils](https://github.com/ktorio/ktor)<br>`io.ktor:ktor-utils` | 3.6.1 | Apache-2.0 | Jetbrains Team | Android, iOS, Desktop |
| [ktor-websocket-serialization](https://github.com/ktorio/ktor)<br>`io.ktor:ktor-websocket-serialization` | 3.6.1 | Apache-2.0 | Jetbrains Team | Android, iOS, Desktop |
| [ktor-websockets](https://github.com/ktorio/ktor)<br>`io.ktor:ktor-websockets` | 3.6.1 | Apache-2.0 | Jetbrains Team | Android, iOS, Desktop |
| language-id<br>`com.google.mlkit:language-id` | 17.0.6 | [ML Kit Terms of Service](https://developers.google.com/ml-kit/terms) |  | Android |
| language-id-common<br>`com.google.mlkit:language-id-common` | 16.1.0 | [ML Kit Terms of Service](https://developers.google.com/ml-kit/terms) |  | Android |
| [Lifecycle Kotlin Extensions](https://developer.android.com/jetpack/androidx/releases/lifecycle#2.11.0)<br>`androidx.lifecycle:lifecycle-runtime-ktx` | 2.11.0 | Apache-2.0 | The Android Open Source Project | Android |
| [Lifecycle LiveData](https://developer.android.com/jetpack/androidx/releases/lifecycle#2.11.0)<br>`androidx.lifecycle:lifecycle-livedata` | 2.11.0 | Apache-2.0 | The Android Open Source Project | Android |
| [Lifecycle LiveData Core](https://developer.android.com/jetpack/androidx/releases/lifecycle#2.11.0)<br>`androidx.lifecycle:lifecycle-livedata-core` | 2.11.0 | Apache-2.0 | The Android Open Source Project | Android |
| [Lifecycle Process](https://developer.android.com/jetpack/androidx/releases/lifecycle#2.11.0)<br>`androidx.lifecycle:lifecycle-process` | 2.11.0 | Apache-2.0 | The Android Open Source Project | Android |
| [Lifecycle Runtime](https://developer.android.com/jetpack/androidx/releases/lifecycle#2.11.0)<br>`androidx.lifecycle:lifecycle-runtime` | 2.11.0 | Apache-2.0 | The Android Open Source Project | Android, iOS, Desktop |
| [Lifecycle Runtime](https://github.com/JetBrains/compose-multiplatform)<br>`org.jetbrains.androidx.lifecycle:lifecycle-runtime` | 2.11.0, 2.9.6 | Apache-2.0 | Compose Multiplatform Team | Android, iOS, Desktop |
| [Lifecycle Runtime Compose](https://developer.android.com/jetpack/androidx/releases/lifecycle#2.11.0)<br>`androidx.lifecycle:lifecycle-runtime-compose` | 2.11.0 | Apache-2.0 | The Android Open Source Project | Android, iOS, Desktop |
| [Lifecycle Runtime Compose](https://github.com/JetBrains/compose-multiplatform)<br>`org.jetbrains.androidx.lifecycle:lifecycle-runtime-compose` | 2.11.0, 2.9.6 | Apache-2.0 | Compose Multiplatform Team | Android, iOS, Desktop |
| [Lifecycle Service](https://developer.android.com/jetpack/androidx/releases/lifecycle#2.11.0)<br>`androidx.lifecycle:lifecycle-service` | 2.11.0 | Apache-2.0 | The Android Open Source Project | Android |
| [Lifecycle ViewModel](https://developer.android.com/jetpack/androidx/releases/lifecycle#2.11.0)<br>`androidx.lifecycle:lifecycle-viewmodel` | 2.11.0 | Apache-2.0 | The Android Open Source Project | Android, iOS, Desktop |
| [Lifecycle ViewModel](https://github.com/JetBrains/compose-multiplatform)<br>`org.jetbrains.androidx.lifecycle:lifecycle-viewmodel` | 2.11.0 | Apache-2.0 | Compose Multiplatform Team | Android, iOS |
| [Lifecycle ViewModel Compose](https://developer.android.com/jetpack/androidx/releases/lifecycle#2.11.0)<br>`androidx.lifecycle:lifecycle-viewmodel-compose` | 2.11.0 | Apache-2.0 | The Android Open Source Project | Android, iOS, Desktop |
| [Lifecycle ViewModel Compose](https://github.com/JetBrains/compose-multiplatform)<br>`org.jetbrains.androidx.lifecycle:lifecycle-viewmodel-compose` | 2.11.0 | Apache-2.0 | Compose Multiplatform Team | Android, iOS |
| [Lifecycle ViewModel Kotlin Extensions](https://developer.android.com/jetpack/androidx/releases/lifecycle#2.11.0)<br>`androidx.lifecycle:lifecycle-viewmodel-ktx` | 2.11.0 | Apache-2.0 | The Android Open Source Project | Android |
| [Lifecycle ViewModel with SavedState](https://developer.android.com/jetpack/androidx/releases/lifecycle#2.11.0)<br>`androidx.lifecycle:lifecycle-viewmodel-savedstate` | 2.11.0 | Apache-2.0 | The Android Open Source Project | Android, iOS, Desktop |
| [Lifecycle ViewModel with SavedState](https://github.com/JetBrains/compose-multiplatform)<br>`org.jetbrains.androidx.lifecycle:lifecycle-viewmodel-savedstate` | 2.11.0 | Apache-2.0 | Compose Multiplatform Team | Android, iOS |
| [Lifecycle-Common](https://developer.android.com/jetpack/androidx/releases/lifecycle#2.11.0)<br>`androidx.lifecycle:lifecycle-common` | 2.11.0 | Apache-2.0 | The Android Open Source Project | Android, iOS, Desktop |
| [Lifecycle-Common](https://github.com/JetBrains/compose-multiplatform)<br>`org.jetbrains.androidx.lifecycle:lifecycle-common` | 2.11.0, 2.9.6 | Apache-2.0 | Compose Multiplatform Team | Android, iOS, Desktop |
| [Lifecycle-Common for Java 8](https://developer.android.com/jetpack/androidx/releases/lifecycle#2.11.0)<br>`androidx.lifecycle:lifecycle-common-java8` | 2.11.0 | Apache-2.0 | The Android Open Source Project | Android |
| [LiveData Core Kotlin Extensions](https://developer.android.com/jetpack/androidx/releases/lifecycle#2.11.0)<br>`androidx.lifecycle:lifecycle-livedata-core-ktx` | 2.11.0 | Apache-2.0 | The Android Open Source Project | Android |
| [Media](https://developer.android.com/jetpack/androidx/releases/media#1.7.0)<br>`androidx.media:media` | 1.7.0 | Apache-2.0 | The Android Open Source Project | Android |
| Media3 common module<br>`androidx.media3:media3-common` | 1.11.1 | Apache-2.0 | The Android Open Source Project | Android |
| Media3 Container module<br>`androidx.media3:media3-container` | 1.11.1 | Apache-2.0 | The Android Open Source Project | Android |
| Media3 database module<br>`androidx.media3:media3-database` | 1.11.1 | Apache-2.0 | The Android Open Source Project | Android |
| Media3 DataSource module<br>`androidx.media3:media3-datasource` | 1.11.1 | Apache-2.0 | The Android Open Source Project | Android |
| Media3 decoder module<br>`androidx.media3:media3-decoder` | 1.11.1 | Apache-2.0 | The Android Open Source Project | Android |
| Media3 Effect module<br>`androidx.media3:media3-effect` | 1.11.1 | Apache-2.0 | The Android Open Source Project | Android |
| Media3 ExoPlayer module<br>`androidx.media3:media3-exoplayer` | 1.11.1 | Apache-2.0 | The Android Open Source Project | Android |
| Media3 Extractor module<br>`androidx.media3:media3-extractor` | 1.11.1 | Apache-2.0 | The Android Open Source Project | Android |
| Media3 Muxer module<br>`androidx.media3:media3-muxer` | 1.11.1 | Apache-2.0 | The Android Open Source Project | Android |
| Media3 Session module<br>`androidx.media3:media3-session` | 1.11.1 | Apache-2.0 | The Android Open Source Project | Android |
| Media3 Transformer module<br>`androidx.media3:media3-transformer` | 1.11.1 | Apache-2.0 | The Android Open Source Project | Android |
| [Navigation Common](https://developer.android.com/jetpack/androidx/releases/navigation#2.10.0)<br>`androidx.navigation:navigation-common` | 2.10.0 | Apache-2.0 | The Android Open Source Project | Android, iOS |
| [Navigation Common](https://github.com/JetBrains/compose-multiplatform)<br>`org.jetbrains.androidx.navigation:navigation-common` | 2.10.0 | Apache-2.0 | Compose Multiplatform Team | Android, iOS |
| [Navigation Event](https://developer.android.com/jetpack/androidx/releases/navigationevent#1.1.2)<br>`androidx.navigationevent:navigationevent` | 1.1.1, 1.1.2 | Apache-2.0 | The Android Open Source Project | Android, iOS, Desktop |
| [Navigation Runtime](https://developer.android.com/jetpack/androidx/releases/navigation#2.10.0)<br>`androidx.navigation:navigation-runtime` | 2.10.0 | Apache-2.0 | The Android Open Source Project | Android, iOS |
| [Navigation Runtime](https://github.com/JetBrains/compose-multiplatform)<br>`org.jetbrains.androidx.navigation:navigation-runtime` | 2.10.0 | Apache-2.0 | Compose Multiplatform Team | Android, iOS |
| [NavigationEvent Compose](https://developer.android.com/jetpack/androidx/releases/navigationevent#1.1.2)<br>`androidx.navigationevent:navigationevent-compose` | 1.1.1, 1.1.2 | Apache-2.0 | The Android Open Source Project | Android, iOS, Desktop |
| [NavigationEvent Compose](https://github.com/JetBrains/compose-multiplatform)<br>`org.jetbrains.androidx.navigationevent:navigationevent-compose` | 1.1.0 | Apache-2.0 | Compose Multiplatform Team | Android, iOS, Desktop |
| [okio](https://github.com/lysine-dev/okio/)<br>`com.squareup.okio:okio` | 3.12.0, 3.18.1 | Apache-2.0 | Square, Inc. | Android, iOS, Desktop |
| [Palette](https://developer.android.com/jetpack/androidx/releases/palette#1.1.0)<br>`androidx.palette:palette` | 1.1.0 | Apache-2.0 | The Android Open Source Project | Android |
| [Palette Kotlin Extensions](https://developer.android.com/jetpack/androidx/releases/palette#1.1.0)<br>`androidx.palette:palette-ktx` | 1.1.0 | Apache-2.0 | The Android Open Source Project | Android |
| play-services-base<br>`com.google.android.gms:play-services-base` | 18.5.0 | [Android Software Development Kit License](https://developer.android.com/studio/terms.html) |  | Android |
| play-services-basement<br>`com.google.android.gms:play-services-basement` | 18.4.0 | [Android Software Development Kit License](https://developer.android.com/studio/terms.html) |  | Android |
| play-services-tasks<br>`com.google.android.gms:play-services-tasks` | 18.2.0 | [Android Software Development Kit License](https://developer.android.com/studio/terms.html) |  | Android |
| [Preferences DataStore](https://developer.android.com/jetpack/androidx/releases/datastore#1.3.0)<br>`androidx.datastore:datastore-preferences` | 1.3.0 | Apache-2.0 | The Android Open Source Project | Android |
| [Preferences DataStore Core](https://developer.android.com/jetpack/androidx/releases/datastore#1.3.0)<br>`androidx.datastore:datastore-preferences-core` | 1.3.0 | Apache-2.0 | The Android Open Source Project | Android, iOS |
| [Preferences DataStore Proto](https://developer.android.com/jetpack/androidx/releases/datastore#1.3.0)<br>`androidx.datastore:datastore-preferences-proto` | 1.3.0 | Apache-2.0 | The Android Open Source Project | Android |
| [Preferences External Protobuf](https://developer.android.com/jetpack/androidx/releases/datastore#1.3.0)<br>`androidx.datastore:datastore-preferences-external-protobuf` | 1.3.0 | BSD-3-Clause | The Android Open Source Project | Android |
| [Profile Installer](https://developer.android.com/jetpack/androidx/releases/profileinstaller#1.4.1)<br>`androidx.profileinstaller:profileinstaller` | 1.4.1 | Apache-2.0 | The Android Open Source Project | Android |
| [Resources for Compose JB](https://github.com/JetBrains/compose-multiplatform)<br>`org.jetbrains.compose.components:components-resources` | 1.12.2 | Apache-2.0 | Compose Multiplatform Team | Android, iOS, Desktop |
| [Room-Common](https://developer.android.com/jetpack/androidx/releases/room#2.8.5)<br>`androidx.room:room-common` | 2.8.5 | Apache-2.0 | The Android Open Source Project | Android, iOS |
| [Room-Runtime](https://developer.android.com/jetpack/androidx/releases/room#2.8.5)<br>`androidx.room:room-runtime` | 2.8.5 | Apache-2.0 | The Android Open Source Project | Android, iOS |
| [Saved State](https://developer.android.com/jetpack/androidx/releases/savedstate#1.5.0)<br>`androidx.savedstate:savedstate` | 1.4.0, 1.5.0 | Apache-2.0 | The Android Open Source Project | Android, iOS, Desktop |
| [Saved State](https://github.com/JetBrains/compose-jb)<br>`org.jetbrains.androidx.savedstate:savedstate` | 1.3.6, 1.4.0 | Apache-2.0 | Compose Multiplatform Team | Android, iOS, Desktop |
| [Saved State Compose](https://developer.android.com/jetpack/androidx/releases/savedstate#1.5.0)<br>`androidx.savedstate:savedstate-compose` | 1.4.0, 1.5.0 | Apache-2.0 | The Android Open Source Project | Android, iOS, Desktop |
| [Saved State Compose](https://github.com/JetBrains/compose-jb)<br>`org.jetbrains.androidx.savedstate:savedstate-compose` | 1.3.6, 1.4.0 | Apache-2.0 | Compose Multiplatform Team | Android, iOS, Desktop |
| [SavedState Kotlin Extensions](https://developer.android.com/jetpack/androidx/releases/savedstate#1.5.0)<br>`androidx.savedstate:savedstate-ktx` | 1.5.0 | Apache-2.0 | The Android Open Source Project | Android |
| [Sentry Kotlin Multiplatform SDK](https://github.com/getsentry/sentry-kotlin-multiplatform)<br>`io.sentry:sentry-kotlin-multiplatform` | 0.30.0 | MIT | Sentry Team and Contributors | Android, iOS |
| [Sentry SDK](https://github.com/getsentry/sentry-java)<br>`io.sentry:sentry` | 8.64.0 | MIT | Sentry Team and Contributors | Android, iOS |
| [Sentry SDK](https://github.com/getsentry/sentry-java)<br>`io.sentry:sentry-android` | 8.64.0 | MIT | Sentry Team and Contributors | Android |
| [Sentry SDK](https://github.com/getsentry/sentry-java)<br>`io.sentry:sentry-android-core` | 8.64.0 | MIT | Sentry Team and Contributors | Android |
| [Sentry SDK](https://github.com/getsentry/sentry-java)<br>`io.sentry:sentry-android-ndk` | 8.64.0 | MIT | Sentry Team and Contributors | Android |
| [Sentry SDK](https://github.com/getsentry/sentry-java)<br>`io.sentry:sentry-android-replay` | 8.64.0 | MIT | Sentry Team and Contributors | Android |
| [Sentry SDK](https://github.com/getsentry/sentry-java)<br>`io.sentry:sentry-bom` | 8.64.0 | MIT | Sentry Team and Contributors | Android, iOS |
| [Sentry SDK](https://github.com/getsentry/sentry-native)<br>`io.sentry:sentry-native-ndk` | 0.17.6 | MIT | Sentry Team and Contributors | Android |
| [Skiko Awt](https://www.github.com/JetBrains/skiko)<br>`org.jetbrains.skiko:skiko-awt` | 0.150.2 | Apache-2.0 | Compose Multiplatform Team | Desktop |
| [Skiko JVM Runtime for Windows X64](https://www.github.com/JetBrains/skiko)<br>`org.jetbrains.skiko:skiko-awt-runtime-windows-x64` | 0.150.2 | Apache-2.0 | Compose Multiplatform Team | Desktop |
| [Skiko KMP](https://www.github.com/JetBrains/skiko)<br>`org.jetbrains.skiko:skiko` | 0.150.2 | Apache-2.0 | Compose Multiplatform Team | iOS, Desktop |
| [SLF4J API Module](http://www.slf4j.org)<br>`org.slf4j:slf4j-api` | 2.0.19 | MIT | Ceki Gulcu | Android, Desktop |
| [SnakeYAML Engine KMP](https://github.com/krzema12/snakeyaml-engine-kmp/)<br>`it.krzeminski:snakeyaml-engine-kmp` | 3.1.1 | Apache-2.0 | Piotr Krzemiński | Android, Desktop |
| [SplashScreen](https://developer.android.com/jetpack/androidx/releases/core#1.2.0)<br>`androidx.core:core-splashscreen` | 1.2.0 | Apache-2.0 | The Android Open Source Project | Android |
| [SQLite](https://developer.android.com/jetpack/androidx/releases/sqlite#2.6.2)<br>`androidx.sqlite:sqlite` | 2.6.2 | Apache-2.0 | The Android Open Source Project | Android, iOS |
| [SQLite Bundled Integration](https://developer.android.com/jetpack/androidx/releases/sqlite#2.6.2)<br>`androidx.sqlite:sqlite-bundled` | 2.6.2 | Apache-2.0 | The Android Open Source Project | Android, iOS |
| [SQLite Framework Integration](https://developer.android.com/jetpack/androidx/releases/sqlite#2.6.2)<br>`androidx.sqlite:sqlite-framework` | 2.6.2 | Apache-2.0 | The Android Open Source Project | Android, iOS |
| [Stately](https://github.com/touchlab/Stately)<br>`co.touchlab:stately-concurrency` | 2.1.0 | Apache-2.0 | Kevin Galligan | Android, iOS |
| [Stately](https://github.com/touchlab/Stately)<br>`co.touchlab:stately-concurrent-collections` | 2.1.0 | Apache-2.0 | Kevin Galligan | Android, iOS |
| [Stately](https://github.com/touchlab/Stately)<br>`co.touchlab:stately-strict` | 2.1.0 | Apache-2.0 | Kevin Galligan | Android, iOS |
| [Support AnimatedVectorDrawable](https://developer.android.com/jetpack/androidx)<br>`androidx.vectordrawable:vectordrawable-animated` | 1.1.0 | Apache-2.0 | The Android Open Source Project | Android |
| [Support Cursor Adapter](http://developer.android.com/tools/extras/support-library.html)<br>`androidx.cursoradapter:cursoradapter` | 1.0.0 | Apache-2.0 | The Android Open Source Project | Android |
| [Support Custom View](http://developer.android.com/tools/extras/support-library.html)<br>`androidx.customview:customview` | 1.0.0 | Apache-2.0 | The Android Open Source Project | Android |
| [Support Drawer Layout](http://developer.android.com/tools/extras/support-library.html)<br>`androidx.drawerlayout:drawerlayout` | 1.0.0 | Apache-2.0 | The Android Open Source Project | Android |
| [Support Interpolators](http://developer.android.com/tools/extras/support-library.html)<br>`androidx.interpolator:interpolator` | 1.0.0 | Apache-2.0 | The Android Open Source Project | Android |
| [Support loader](http://developer.android.com/tools/extras/support-library.html)<br>`androidx.loader:loader` | 1.0.0 | Apache-2.0 | The Android Open Source Project | Android |
| [Support VectorDrawable](https://developer.android.com/jetpack/androidx)<br>`androidx.vectordrawable:vectordrawable` | 1.1.0 | Apache-2.0 | The Android Open Source Project | Android |
| [Support View Pager](http://developer.android.com/tools/extras/support-library.html)<br>`androidx.viewpager:viewpager` | 1.0.0 | Apache-2.0 | The Android Open Source Project | Android |
| [Tracing](https://developer.android.com/jetpack/androidx/releases/tracing#2.0.1)<br>`androidx.tracing:tracing` | 2.0.1 | Apache-2.0 | The Android Open Source Project | Android |
| [Tracing Kotlin Extensions](https://developer.android.com/jetpack/androidx/releases/tracing#2.0.1)<br>`androidx.tracing:tracing-ktx` | 2.0.1 | Apache-2.0 | The Android Open Source Project | Android |
| transport-api<br>`com.google.android.datatransport:transport-api` | 2.2.1 | Apache-2.0 |  | Android |
| transport-backend-cct<br>`com.google.android.datatransport:transport-backend-cct` | 2.3.3 | Apache-2.0 |  | Android |
| transport-runtime<br>`com.google.android.datatransport:transport-runtime` | 2.2.6 | Apache-2.0 |  | Android |
| [UrlEncoder for Kotlin Multiplatform](https://github.com/ethauvin/urlencoder)<br>`net.thauvin.erik.urlencoder:urlencoder-lib` | 1.6.0 | Apache-2.0 | Erik C. Thauvin, Adam, Geert Bevin | Android, Desktop |
| [VersionedParcelable](http://developer.android.com/tools/extras/support-library.html)<br>`androidx.versionedparcelable:versionedparcelable` | 1.1.1 | Apache-2.0 | The Android Open Source Project | Android |
| [WindowManager](https://developer.android.com/jetpack/androidx/releases/window#1.5.0)<br>`androidx.window:window` | 1.5.0 | Apache-2.0 | The Android Open Source Project | Android |
| [WindowManager Core](https://developer.android.com/jetpack/androidx/releases/window#1.5.0)<br>`androidx.window:window-core` | 1.5.0 | Apache-2.0 | The Android Open Source Project | Android |
| [WorkManager Kotlin Extensions](https://developer.android.com/jetpack/androidx/releases/work#2.12.0)<br>`androidx.work:work-runtime-ktx` | 2.12.0 | Apache-2.0 | The Android Open Source Project | Android |
| [WorkManager Runtime](https://developer.android.com/jetpack/androidx/releases/work#2.12.0)<br>`androidx.work:work-runtime` | 2.12.0 | Apache-2.0 | The Android Open Source Project | Android |

## Rust Libraries

| Name | Version | License | Copyright holders | Used for |
|---|---|---|---|---|
| [aho-corasick](https://github.com/BurntSushi/aho-corasick) | 1.1.5 | MIT | Andrew Gallant | Listening mode effect renderer |
| [allocator-api2](https://github.com/zakarumych/allocator-api2) | 0.2.22 | MIT | Zakarum | Listening mode effect renderer |
| [android_log-sys](https://github.com/rust-mobile/android_log-sys-rs) | 0.3.2 | MIT | The android_log_sys Developers | Listening mode effect renderer |
| [android_logger](https://github.com/rust-mobile/android_logger-rs) | 0.15.1 | MIT | The android_logger Developers | Listening mode effect renderer |
| [android_system_properties](https://github.com/nical/android_system_properties) | 0.1.7 | MIT | Nicolas Silva | Listening mode effect renderer |
| [arrayvec](https://github.com/bluss/arrayvec) | 0.7.9 | MIT | bluss | Listening mode effect renderer |
| [ash](https://github.com/ash-rs/ash) | 0.38.0+1.3.281 | MIT | Maik Klein, Benjamin Saunders, Marijn Suijten | Listening mode effect renderer |
| [audio-codec-algorithms](https://github.com/karip/audio-codec-algorithms) | 0.8.1 | Apache-2.0 |  | Karaoke pitch engine |
| [audioadapter](https://github.com/HEnquist/audioadapter-rs) | 5.0.0 | MIT | HEnquist | Karaoke pitch engine |
| [audioadapter-buffers](https://github.com/HEnquist/audioadapter-buffers-rs) | 5.2.0 | MIT | HEnquist | Karaoke pitch engine |
| [audioadapter-sample](https://github.com/HEnquist/audioadapter-sample-rs) | 5.2.0 | MIT | HEnquist | Karaoke pitch engine |
| [bit-set](https://github.com/contain-rs/bit-set) | 0.10.0 | MIT | Alexis Beingessner | Listening mode effect renderer |
| [bit-vec](https://github.com/contain-rs/bit-vec) | 0.9.1 | MIT | Alexis Beingessner | Listening mode effect renderer |
| [bitflags](https://github.com/bitflags/bitflags) | 2.13.2 | MIT | The Rust Project Developers | Listening mode effect renderer |
| [block2](https://github.com/madsmtm/objc2) | 0.6.2 | MIT | Mads Marquart | Listening mode effect renderer |
| [bytemuck](https://github.com/Lokathor/bytemuck) | 1.25.2 | MIT | Lokathor | Listening mode effect renderer |
| [bytes](https://github.com/tokio-rs/bytes) | 1.12.2 | MIT | Carl Lerche, Sean McArthur | Karaoke pitch engine, Listening mode effect renderer |
| [cesu8](https://github.com/emk/cesu8-rs) | 1.1.0 | MIT | Eric Kidd | Karaoke pitch engine, Listening mode effect renderer |
| [cfg-if](https://github.com/rust-lang/cfg-if) | 1.0.5 | MIT | Alex Crichton | Karaoke pitch engine, Listening mode effect renderer |
| [codespan-reporting](https://github.com/brendanzab/codespan) | 0.13.1 | Apache-2.0 | Brendan Zabarauskas | Listening mode effect renderer |
| [combine](https://github.com/Marwes/combine) | 4.6.9 | MIT | Markus Westerlind | Karaoke pitch engine, Listening mode effect renderer |
| [dispatch2](https://github.com/madsmtm/objc2) | 0.3.1 | MIT | Mads Marquart, Mary | Listening mode effect renderer |
| [dlib](https://github.com/elinorbgr/dlib) | 0.5.3 | MIT | Elinor Berger | Listening mode effect renderer |
| [env_filter](https://github.com/rust-cli/env_logger) | 0.1.4 | MIT |  | Listening mode effect renderer |
| [equivalent](https://github.com/indexmap-rs/equivalent) | 1.0.3 | MIT |  | Listening mode effect renderer |
| [foldhash](https://github.com/orlp/foldhash) | 0.2.0 | Zlib | Orson Peters | Listening mode effect renderer |
| [glow](https://github.com/grovesNL/glow) | 0.17.0 | MIT | Joshua Groves, Dzmitry Malyshau | Listening mode effect renderer |
| [gpu-allocator](https://github.com/Traverse-Research/gpu-allocator) | 0.28.0 | MIT | Traverse Research | Listening mode effect renderer |
| [half](https://github.com/VoidStarKat/half-rs) | 2.7.1 | MIT | Kathryn Long | Listening mode effect renderer |
| [hashbrown](https://github.com/rust-lang/hashbrown) | 0.16.1 | MIT | Amanieu d'Antras | Listening mode effect renderer |
| [hashbrown](https://github.com/rust-lang/hashbrown) | 0.17.2 | MIT |  | Listening mode effect renderer |
| [indexmap](https://github.com/indexmap-rs/indexmap) | 2.14.2 | MIT |  | Listening mode effect renderer |
| [jni](https://github.com/jni-rs/jni-rs) | 0.21.1 | MIT | Josh Chase | Karaoke pitch engine, Listening mode effect renderer |
| [jni-sys](https://github.com/jni-rs/jni-sys) | 0.3.1 | MIT | Steven Fackler | Karaoke pitch engine, Listening mode effect renderer |
| [jni-sys](https://github.com/jni-rs/jni-sys) | 0.4.1 | MIT | Steven Fackler, Robert Bragg | Karaoke pitch engine, Listening mode effect renderer |
| [khronos-egl](https://github.com/timothee-haudebourg/khronos-egl) | 6.0.0 | MIT | Timothée Haudebourg, Sean Kerr | Listening mode effect renderer |
| [libc](https://github.com/rust-lang/libc) | 0.2.191 | MIT |  | Listening mode effect renderer |
| [libloading](https://github.com/nagisa/rust_libloading/) | 0.8.9 | ISC | Simonas Kazlauskas | Listening mode effect renderer |
| [libloading](https://github.com/nagisa/rust_libloading/) | 0.9.1 | ISC | Simonas Kazlauskas | Karaoke pitch engine |
| [libm](https://github.com/rust-lang/compiler-builtins) | 0.2.16 | MIT | Alex Crichton, Amanieu d'Antras, Jorge Aparicio, Trevor Gross | Listening mode effect renderer |
| [lock_api](https://github.com/Amanieu/parking_lot) | 0.4.14 | MIT | Amanieu d'Antras | Listening mode effect renderer |
| [log](https://github.com/rust-lang/log) | 0.4.35 | MIT | The Rust Project Developers | Karaoke pitch engine, Listening mode effect renderer |
| [matrixmultiply](https://github.com/bluss/matrixmultiply/) | 0.3.11 | MIT | bluss, R. Janis Goldschmidt | Karaoke pitch engine |
| [memchr](https://github.com/BurntSushi/memchr) | 2.8.3 | MIT | Andrew Gallant, bluss | Listening mode effect renderer |
| [memchr](https://github.com/BurntSushi/memchr) | 2.8.4 | MIT | Andrew Gallant, bluss | Karaoke pitch engine |
| [naga](https://github.com/gfx-rs/wgpu) | 30.0.2 | MIT | gfx-rs developers | Listening mode effect renderer |
| [naga-types](https://github.com/gfx-rs/wgpu) | 30.0.2 | MIT | gfx-rs developers | Listening mode effect renderer |
| [ndarray](https://github.com/rust-ndarray/ndarray) | 0.17.2 | MIT | Ulrik Sverdrup "bluss", Jim Turner | Karaoke pitch engine |
| [ndk-sys](https://github.com/rust-mobile/ndk) | 0.6.0+11769913 | MIT | The Rust Windowing contributors | Listening mode effect renderer |
| [num-complex](https://github.com/rust-num/num-complex) | 0.4.6 | MIT | The Rust Project Developers | Karaoke pitch engine |
| [num-integer](https://github.com/rust-num/num-integer) | 0.1.47 | MIT | The Rust Project Developers | Karaoke pitch engine |
| [num-traits](https://github.com/rust-num/num-traits) | 0.2.19 | MIT | The Rust Project Developers | Karaoke pitch engine, Listening mode effect renderer |
| [objc2](https://github.com/madsmtm/objc2) | 0.6.5 | MIT | Mads Marquart | Listening mode effect renderer |
| [objc2-core-foundation](https://github.com/madsmtm/objc2) | 0.3.2 | MIT |  | Listening mode effect renderer |
| [objc2-core-graphics](https://github.com/madsmtm/objc2) | 0.3.2 | MIT |  | Listening mode effect renderer |
| [objc2-encode](https://github.com/madsmtm/objc2) | 4.1.0 | MIT | Mads Marquart | Listening mode effect renderer |
| [objc2-foundation](https://github.com/madsmtm/objc2) | 0.3.2 | MIT |  | Listening mode effect renderer |
| [objc2-io-surface](https://github.com/madsmtm/objc2) | 0.3.2 | MIT |  | Listening mode effect renderer |
| [objc2-metal](https://github.com/madsmtm/objc2) | 0.3.2 | MIT |  | Listening mode effect renderer |
| [objc2-quartz-core](https://github.com/madsmtm/objc2) | 0.3.2 | MIT |  | Listening mode effect renderer |
| [once_cell](https://github.com/matklad/once_cell) | 1.21.4 | MIT | Aleksey Kladov | Karaoke pitch engine, Listening mode effect renderer |
| [ordered-float](https://github.com/reem/rust-ordered-float) | 5.5.1 | MIT | Jonathan Reem, Matt Brubeck | Listening mode effect renderer |
| [ort](https://github.com/pykeio/ort) | 2.0.0-rc.15 | MIT | pyke.io, Nicolas Bigaouette | Karaoke pitch engine |
| [ort-sys](https://github.com/pykeio/ort) | 2.0.0-rc.15 | MIT | pyke.io | Karaoke pitch engine |
| [parking_lot](https://github.com/Amanieu/parking_lot) | 0.12.5 | MIT | Amanieu d'Antras | Listening mode effect renderer |
| [parking_lot_core](https://github.com/Amanieu/parking_lot) | 0.9.12 | MIT | Amanieu d'Antras | Listening mode effect renderer |
| [pin-project-lite](https://github.com/taiki-e/pin-project-lite) | 0.2.19 | MIT |  | Karaoke pitch engine |
| [pollster](https://github.com/zesterer/pollster) | 1.0.3 | MIT | Joshua Barretto | Listening mode effect renderer |
| [presser](https://github.com/EmbarkStudios/presser) | 0.3.1 | MIT | Embark, Gray Olson | Listening mode effect renderer |
| [primal-check](https://github.com/huonw/primal) | 0.3.4 | MIT | Huon Wilson | Karaoke pitch engine |
| [profiling](https://github.com/aclysma/profiling) | 1.0.18 | MIT | Philip Degarmo | Listening mode effect renderer |
| [raw-window-handle](https://github.com/rust-windowing/raw-window-handle) | 0.6.2 | MIT | Osspial | Listening mode effect renderer |
| [raw-window-metal](https://github.com/rust-windowing/raw-window-metal) | 1.1.0 | MIT |  | Listening mode effect renderer |
| [rawpointer](https://github.com/bluss/rawpointer/) | 0.2.1 | MIT | bluss | Karaoke pitch engine |
| [realfft](https://github.com/HEnquist/realfft) | 3.5.1 | MIT | HEnquist | Karaoke pitch engine |
| [regex](https://github.com/rust-lang/regex) | 1.13.2 | MIT | The Rust Project Developers, Andrew Gallant | Listening mode effect renderer |
| [regex-automata](https://github.com/rust-lang/regex) | 0.4.19 | MIT | The Rust Project Developers, Andrew Gallant | Listening mode effect renderer |
| [regex-syntax](https://github.com/rust-lang/regex) | 0.8.12 | MIT | The Rust Project Developers, Andrew Gallant | Listening mode effect renderer |
| [renderdoc-sys](https://github.com/ebkalderon/renderdoc-rs) | 1.1.0 | MIT | Eyal Kalderon | Listening mode effect renderer |
| [rubato](https://github.com/HEnquist/rubato) | 5.1.0 | MIT | HEnquist | Karaoke pitch engine |
| [rustc-hash](https://github.com/rust-lang-nursery/rustc-hash) | 1.1.0 | MIT | The Rust Project Developers | Listening mode effect renderer |
| [rustfft](https://github.com/ejmahler/RustFFT) | 6.4.1 | MIT | Allen Welkie, Elliott Mahler | Karaoke pitch engine |
| [scopeguard](https://github.com/bluss/scopeguard) | 1.2.0 | MIT | bluss | Listening mode effect renderer |
| [smallvec](https://github.com/smallvec/smallvec) | 1.16.6 | MIT | The Servo Project Developers | Karaoke pitch engine, Listening mode effect renderer |
| [spirv](https://github.com/gfx-rs/rspirv) | 0.4.0+sdk-1.4.341.0 | Apache-2.0 | Lei Zhang | Listening mode effect renderer |
| [static_assertions](https://github.com/nvzqz/static-assertions-rs) | 1.1.0 | MIT | Nikolai Vazquez | Listening mode effect renderer |
| [strength_reduce](http://github.com/ejmahler/strength_reduce) | 0.2.4 | MIT | Elliott Mahler | Karaoke pitch engine |
| [thiserror](https://github.com/dtolnay/thiserror) | 1.0.69 | MIT | David Tolnay | Karaoke pitch engine, Listening mode effect renderer |
| [thiserror](https://github.com/dtolnay/thiserror) | 2.0.21 | MIT | David Tolnay | Listening mode effect renderer |
| [tracing](https://github.com/tokio-rs/tracing) | 0.1.44 | MIT | Eliza Weisman, Tokio Contributors | Karaoke pitch engine |
| [tracing-core](https://github.com/tokio-rs/tracing) | 0.1.36 | MIT | Tokio Contributors | Karaoke pitch engine |
| [transpose](https://github.com/ejmahler/transpose) | 0.2.3 | MIT | Elliott Mahler | Karaoke pitch engine |
| [unicode-ident](https://github.com/dtolnay/unicode-ident) | 1.0.27 | MIT AND Unicode-3.0 | David Tolnay | Listening mode effect renderer |
| [unicode-width](https://github.com/unicode-rs/unicode-width) | 0.2.3 | MIT | kwantam, Manish Goregaokar | Listening mode effect renderer |
| [wayland-sys](https://github.com/smithay/wayland-rs) | 0.31.11 | MIT | Elinor Berger | Listening mode effect renderer |
| [wgpu](https://github.com/gfx-rs/wgpu) | 30.0.2 | MIT | gfx-rs developers | Listening mode effect renderer |
| [wgpu-core](https://github.com/gfx-rs/wgpu) | 30.0.2 | MIT | gfx-rs developers | Listening mode effect renderer |
| [wgpu-core-deps-apple](https://github.com/gfx-rs/wgpu) | 30.0.2 | MIT | gfx-rs developers | Listening mode effect renderer |
| [wgpu-core-deps-windows-linux-android](https://github.com/gfx-rs/wgpu) | 30.0.2 | MIT | gfx-rs developers | Listening mode effect renderer |
| [wgpu-hal](https://github.com/gfx-rs/wgpu) | 30.0.2 | MIT | gfx-rs developers | Listening mode effect renderer |
| [wgpu-naga-bridge](https://github.com/gfx-rs/wgpu) | 30.0.2 | MIT | gfx-rs developers | Listening mode effect renderer |
| [wgpu-types](https://github.com/gfx-rs/wgpu) | 30.0.2 | MIT | gfx-rs developers | Listening mode effect renderer |
| [windowfunctions](https://github.com/HEnquist/windowfunctions-rs) | 0.1.1 | MIT | HEnquist | Karaoke pitch engine |
| [zerocopy](https://github.com/google/zerocopy) | 0.8.66 | MIT |  | Listening mode effect renderer |

## License Texts

The full text of MPL-2.0 is at <https://www.mozilla.org/MPL/2.0/>.

### Apache-2.0

```
Apache License
Version 2.0, January 2004
http://www.apache.org/licenses/

TERMS AND CONDITIONS FOR USE, REPRODUCTION, AND DISTRIBUTION

1. Definitions.

"License" shall mean the terms and conditions for use, reproduction, and distribution as defined by Sections 1 through 9 of this document.

"Licensor" shall mean the copyright owner or entity authorized by the copyright owner that is granting the License.

"Legal Entity" shall mean the union of the acting entity and all other entities that control, are controlled by, or are under common control with that entity. For the purposes of this definition, "control" means (i) the power, direct or indirect, to cause the direction or management of such entity, whether by contract or otherwise, or (ii) ownership of fifty percent (50%) or more of the outstanding shares, or (iii) beneficial ownership of such entity.

"You" (or "Your") shall mean an individual or Legal Entity exercising permissions granted by this License.

"Source" form shall mean the preferred form for making modifications, including but not limited to software source code, documentation source, and configuration files.

"Object" form shall mean any form resulting from mechanical transformation or translation of a Source form, including but not limited to compiled object code, generated documentation, and conversions to other media types.

"Work" shall mean the work of authorship, whether in Source or Object form, made available under the License, as indicated by a copyright notice that is included in or attached to the work (an example is provided in the Appendix below).

"Derivative Works" shall mean any work, whether in Source or Object form, that is based on (or derived from) the Work and for which the editorial revisions, annotations, elaborations, or other modifications represent, as a whole, an original work of authorship. For the purposes of this License, Derivative Works shall not include works that remain separable from, or merely link (or bind by name) to the interfaces of, the Work and Derivative Works thereof.

"Contribution" shall mean any work of authorship, including the original version of the Work and any modifications or additions to that Work or Derivative Works thereof, that is intentionally submitted to Licensor for inclusion in the Work by the copyright owner or by an individual or Legal Entity authorized to submit on behalf of the copyright owner. For the purposes of this definition, "submitted" means any form of electronic, verbal, or written communication sent to the Licensor or its representatives, including but not limited to communication on electronic mailing lists, source code control systems, and issue tracking systems that are managed by, or on behalf of, the Licensor for the purpose of discussing and improving the Work, but excluding communication that is conspicuously marked or otherwise designated in writing by the copyright owner as "Not a Contribution."

"Contributor" shall mean Licensor and any individual or Legal Entity on behalf of whom a Contribution has been received by Licensor and subsequently incorporated within the Work.

2. Grant of Copyright License. Subject to the terms and conditions of this License, each Contributor hereby grants to You a perpetual, worldwide, non-exclusive, no-charge, royalty-free, irrevocable copyright license to reproduce, prepare Derivative Works of, publicly display, publicly perform, sublicense, and distribute the Work and such Derivative Works in Source or Object form.

3. Grant of Patent License. Subject to the terms and conditions of this License, each Contributor hereby grants to You a perpetual, worldwide, non-exclusive, no-charge, royalty-free, irrevocable (except as stated in this section) patent license to make, have made, use, offer to sell, sell, import, and otherwise transfer the Work, where such license applies only to those patent claims licensable by such Contributor that are necessarily infringed by their Contribution(s) alone or by combination of their Contribution(s) with the Work to which such Contribution(s) was submitted. If You institute patent litigation against any entity (including a cross-claim or counterclaim in a lawsuit) alleging that the Work or a Contribution incorporated within the Work constitutes direct or contributory patent infringement, then any patent licenses granted to You under this License for that Work shall terminate as of the date such litigation is filed.

4. Redistribution. You may reproduce and distribute copies of the Work or Derivative Works thereof in any medium, with or without modifications, and in Source or Object form, provided that You meet the following conditions:

     (a) You must give any other recipients of the Work or Derivative Works a copy of this License; and

     (b) You must cause any modified files to carry prominent notices stating that You changed the files; and

     (c) You must retain, in the Source form of any Derivative Works that You distribute, all copyright, patent, trademark, and attribution notices from the Source form of the Work, excluding those notices that do not pertain to any part of the Derivative Works; and

     (d) If the Work includes a "NOTICE" text file as part of its distribution, then any Derivative Works that You distribute must include a readable copy of the attribution notices contained within such NOTICE file, excluding those notices that do not pertain to any part of the Derivative Works, in at least one of the following places: within a NOTICE text file distributed as part of the Derivative Works; within the Source form or documentation, if provided along with the Derivative Works; or, within a display generated by the Derivative Works, if and wherever such third-party notices normally appear. The contents of the NOTICE file are for informational purposes only and do not modify the License. You may add Your own attribution notices within Derivative Works that You distribute, alongside or as an addendum to the NOTICE text from the Work, provided that such additional attribution notices cannot be construed as modifying the License.

     You may add Your own copyright statement to Your modifications and may provide additional or different license terms and conditions for use, reproduction, or distribution of Your modifications, or for any such Derivative Works as a whole, provided Your use, reproduction, and distribution of the Work otherwise complies with the conditions stated in this License.

5. Submission of Contributions. Unless You explicitly state otherwise, any Contribution intentionally submitted for inclusion in the Work by You to the Licensor shall be under the terms and conditions of this License, without any additional terms or conditions. Notwithstanding the above, nothing herein shall supersede or modify the terms of any separate license agreement you may have executed with Licensor regarding such Contributions.

6. Trademarks. This License does not grant permission to use the trade names, trademarks, service marks, or product names of the Licensor, except as required for reasonable and customary use in describing the origin of the Work and reproducing the content of the NOTICE file.

7. Disclaimer of Warranty. Unless required by applicable law or agreed to in writing, Licensor provides the Work (and each Contributor provides its Contributions) on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied, including, without limitation, any warranties or conditions of TITLE, NON-INFRINGEMENT, MERCHANTABILITY, or FITNESS FOR A PARTICULAR PURPOSE. You are solely responsible for determining the appropriateness of using or redistributing the Work and assume any risks associated with Your exercise of permissions under this License.

8. Limitation of Liability. In no event and under no legal theory, whether in tort (including negligence), contract, or otherwise, unless required by applicable law (such as deliberate and grossly negligent acts) or agreed to in writing, shall any Contributor be liable to You for damages, including any direct, indirect, special, incidental, or consequential damages of any character arising as a result of this License or out of the use or inability to use the Work (including but not limited to damages for loss of goodwill, work stoppage, computer failure or malfunction, or any and all other commercial damages or losses), even if such Contributor has been advised of the possibility of such damages.

9. Accepting Warranty or Additional Liability. While redistributing the Work or Derivative Works thereof, You may choose to offer, and charge a fee for, acceptance of support, warranty, indemnity, or other liability obligations and/or rights consistent with this License. However, in accepting such obligations, You may act only on Your own behalf and on Your sole responsibility, not on behalf of any other Contributor, and only if You agree to indemnify, defend, and hold each Contributor harmless for any liability incurred by, or claims asserted against, such Contributor by reason of your accepting any such warranty or additional liability.

END OF TERMS AND CONDITIONS

APPENDIX: How to apply the Apache License to your work.

To apply the Apache License to your work, attach the following boilerplate notice, with the fields enclosed by brackets "[]" replaced with your own identifying information. (Don't include the brackets!)  The text should be enclosed in the appropriate comment syntax for the file format. We also recommend that a file or class name and description of purpose be included on the same "printed page" as the copyright notice for easier identification within third-party archives.

Copyright [yyyy] [name of copyright owner]

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```

### BSD-2-Clause

```
Copyright (c) <year> <owner> 

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

### BSD-3-Clause

```
Copyright (c) <<var;name=copyright;original= <year> <owner>;match=.+>>. All rights reserved. 

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer. 

2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution. 

3. Neither the name of <<var;name=organizationClause3;original=the copyright holder;match=.+>> nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY <<var;name=copyrightHolderAsIs;original=THE COPYRIGHT HOLDERS AND CONTRIBUTORS;match=.+>> "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL <<var;name=copyrightHolderLiability;original=THE COPYRIGHT HOLDER OR CONTRIBUTORS;match=.+>> BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

### ISC

```
ISC License

Copyright <year> <owner> 

Permission to use, copy, modify, and/or distribute this software for any purpose with or without fee is hereby granted, provided that the above copyright notice and this permission notice appear in all copies.

THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THIS SOFTWARE.
```

### MIT

```
MIT License

Copyright (c) <year> <copyright holders>

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```

### Unicode-3.0

```
UNICODE LICENSE V3

COPYRIGHT AND PERMISSION NOTICE

Copyright © 1991-2023 Unicode, Inc.

NOTICE TO USER: Carefully read the following legal agreement. BY
DOWNLOADING, INSTALLING, COPYING OR OTHERWISE USING DATA FILES, AND/OR
SOFTWARE, YOU UNEQUIVOCALLY ACCEPT, AND AGREE TO BE BOUND BY, ALL OF THE
TERMS AND CONDITIONS OF THIS AGREEMENT. IF YOU DO NOT AGREE, DO NOT
DOWNLOAD, INSTALL, COPY, DISTRIBUTE OR USE THE DATA FILES OR SOFTWARE.

Permission is hereby granted, free of charge, to any person obtaining a
copy of data files and any associated documentation (the "Data Files") or
software and any associated documentation (the "Software") to deal in the
Data Files or Software without restriction, including without limitation
the rights to use, copy, modify, merge, publish, distribute, and/or sell
copies of the Data Files or Software, and to permit persons to whom the
Data Files or Software are furnished to do so, provided that either (a)
this copyright and permission notice appear with all copies of the Data
Files or Software, or (b) this copyright and permission notice appear in
associated Documentation.

THE DATA FILES AND SOFTWARE ARE PROVIDED "AS IS", WITHOUT WARRANTY OF ANY
KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT OF
THIRD PARTY RIGHTS.

IN NO EVENT SHALL THE COPYRIGHT HOLDER OR HOLDERS INCLUDED IN THIS NOTICE
BE LIABLE FOR ANY CLAIM, OR ANY SPECIAL INDIRECT OR CONSEQUENTIAL DAMAGES,
OR ANY DAMAGES WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS,
WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION,
ARISING OUT OF OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THE DATA
FILES OR SOFTWARE.

Except as contained in this notice, the name of a copyright holder shall
not be used in advertising or otherwise to promote the sale, use or other
dealings in these Data Files or Software without prior written
authorization of the copyright holder.
```

### Zlib

```
zlib License

This software is provided 'as-is', without any express or implied warranty.  In no event will the authors be held liable for any damages arising from the use of this software.

Permission is granted to anyone to use this software for any purpose, including commercial applications, and to alter it and redistribute it freely, subject to the following restrictions:

     1. The origin of this software must not be misrepresented; you must not claim that you wrote the original software. If you use this software in a product, an acknowledgment in the product documentation would be appreciated but is not required.

     2. Altered source versions must be plainly marked as such, and must not be misrepresented as being the original software.

     3. This notice may not be removed or altered from any source distribution.
```

### IPADIC

```
Copyright 2000, 2001, 2002, 2003 Nara Institute of Science
and Technology.  All Rights Reserved.

Use, reproduction, and distribution of this software is permitted.
Any copy of this software, whether in its original form or modified,
must include both the above copyright notice and the following
paragraphs.

Nara Institute of Science and Technology (NAIST),
the copyright holders, disclaims all warranties with regard to this
software, including all implied warranties of merchantability and
fitness, in no event shall NAIST be liable for
any special, indirect or consequential damages or any damages
whatsoever resulting from loss of use, data or profits, whether in an
action of contract, negligence or other tortuous action, arising out
of or in connection with the use or performance of this software.

A large portion of the dictionary entries
originate from ICOT Free Software.  The following conditions for ICOT
Free Software applies to the current dictionary as well.

Each User may also freely distribute the Program, whether in its
original form or modified, to any third party or parties, PROVIDED
that the provisions of Section 3 ("NO WARRANTY") will ALWAYS appear
on, or be attached to, the Program, which is distributed substantially
in the same form as set out herein and that such intended
distribution, if actually made, will neither violate or otherwise
contravene any of the laws and regulations of the countries having
jurisdiction over the User or the intended distribution itself.

NO WARRANTY

The program was produced on an experimental basis in the course of the
research and development conducted during the project and is provided
to users as so produced on an experimental basis.  Accordingly, the
program is provided without any warranty whatsoever, whether express,
implied, statutory or otherwise.  The term "warranty" used herein
includes, but is not limited to, any warranty of the quality,
performance, merchantability and fitness for a particular purpose of
the program and the nonexistence of any infringement or violation of
any right of any third party.

Each user of the program will agree and understand, and be deemed to
have agreed and understood, that there is no warranty whatsoever for
the program and, accordingly, the entire risk arising from or
otherwise connected with the program is assumed by the user.

Therefore, neither ICOT, the copyright holder, or any other
organization that participated in or was otherwise related to the
development of the program and their respective officials, directors,
officers and other employees shall be held liable for any and all
damages, including, without limitation, general, special, incidental
and consequential damages, arising out of or otherwise in connection
with the use or inability to use the program or any product, material
or result produced or otherwise obtained by using the program,
regardless of whether they have been advised of, or otherwise had
knowledge of, the possibility of such damages at any time during the
project or thereafter.  Each user will be deemed to have agreed to the
foregoing by his or her commencement of use of the program.  The term
"use" as used herein includes, but is not limited to, the use,
modification, copying and distribution of the program and the
production of secondary products from the program.

In the case where the program, whether in its original form or
modified, was distributed or delivered to or received by a user from
any person, organization or entity other than ICOT, unless it makes or
grants independently of ICOT any specific warranty to the user in
writing, such person, organization or entity, will also be exempted
from and not be held liable to the user for any such damages as noted
above as far as the program is concerned.
```
