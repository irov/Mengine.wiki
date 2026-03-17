# Plugins

Mengine использует модульную систему плагинов для расширения функциональности. На данный момент доступно **80+** плагинов.

---

## Система плагинов

```cpp
class PluginInterface : public Factorable, public ScriptEmbeddable
{
    virtual const ConstString & getPluginName() const = 0;
    virtual bool initializePlugin() = 0;
    virtual void finalizePlugin() = 0;
    virtual void setDynamicLoad( bool _dynamicLoad ) = 0;
    virtual void setFrameworkMode( bool _frameworkMode ) = 0;
};
```

**Категории плагинов:**
- **Framework** — встроенные, всегда загружаются
- **Dynamic** — загружаются по требованию, могут выгружаться
- **System** — системные интеграции

---

## Форматы изображений

| Плагин | Описание |
|--------|----------|
| **PNGPlugin** | Формат PNG |
| **JPEGPlugin** | Формат JPEG |
| **WebPPlugin** | Формат WebP |
| **DDSPlugin** | Формат DDS (DirectDraw Surface) |
| **ETC1Plugin** | Формат ETC1 (сжатие для мобильных GPU) |
| **PVRTCPlugin** | Формат PVRTC (Apple GPU) |
| **AV1Plugin** | Формат AV1 (современное сжатие) |
| **ImageCodecPlugin** | Общая система кодеков изображений |
| **BitmapFontPlugin** | Растровые шрифты |

---

## Аудио и видео

| Плагин | Описание |
|--------|----------|
| **OggVorbisPlugin** | Формат Ogg Vorbis |
| **WAVPlugin** | Формат WAV |
| **TheoraPlugin** | Видео формат Theora |
| **MoviePlugin** | Система ресурсов для кинороликов |
| **VideoPlugin** | Проигрывание видео |

---

## Архивы и сжатие

| Плагин | Описание |
|--------|----------|
| **ZipPlugin** | Сжатие и архивация ZIP (zlib) |
| **LZ4Plugin** | Сжатие LZ4 |

---

## Графика и анимация

| Плагин | Описание |
|--------|----------|
| **GraphicsPlugin** | Графические примитивы и рисование |
| **AstralaxPlugin** | Система частиц Astralax (MAGIC) |
| **DazzlePlugin** | Система частиц Dazzle |
| **SpinePlugin** | Скелетная анимация Spine |
| **OzzAnimationPlugin** | Анимационный фреймворк Ozz |
| **TexturepackerPlugin** | Текстурные атласы TexturePacker |

---

## Текст и данные

| Плагин | Описание |
|--------|----------|
| **TTFPlugin** | Шрифты TrueType (FreeType) |
| **TextValidatePlugin** | Валидация текстовых ресурсов |
| **JSONPlugin** | Парсинг и сериализация JSON |
| **INIPlugin** | Чтение INI-файлов |
| **MetabufPlugin** | Бинарная сериализация MetaBuf |
| **XMLToBinPlugin** | Конвертация XML в бинарный формат |

---

## Физика и AI

| Плагин | Описание |
|--------|----------|
| **Box2DPlugin** | Физический движок Box2D |
| **GOAPPlugin** | AI: Goal Oriented Action Planning |
| **PathfinderPlugin** | Алгоритм поиска пути |

---

## Отладка и разработка

| Плагин | Описание |
|--------|----------|
| **DebugPanelPlugin** | Отладочная панель |
| **CameraDebugGizmoPlugin** | Гизмо камеры для отладки |
| **NodeDebuggerPlugin** | Отладчик нодов сцены |
| **NodeDebugRenderPlugin** | Визуализация отладочной информации нодов |
| **TextureMonitorPlugin** | Мониторинг текстур |
| **ResourceDebuggerPlugin** | Отладчик ресурсов |
| **ResourceValidatePlugin** | Валидация ресурсов |
| **ResourceConvertPlugin** | Конвертация ресурсов |
| **DevelopmentConverterPlugin** | Конвертеры для разработки |
| **FileModifyHookPlugin** | Отслеживание изменений файлов |
| **DevToDebugPlugin** | Интеграция DevToDev для отладки |

---

## Профилирование и мониторинг

| Плагин | Описание |
|--------|----------|
| **OptickPlugin** | Профайлер Optick |
| **RenderDocPlugin** | Интеграция RenderDoc для отладки графики |
| **MemoryUsageMonitorPlugin** | Мониторинг использования памяти |

---

## Apple-платформы

| Плагин | Описание |
|--------|----------|
| **AppleAdjustPlugin** | Трекинг Adjust |
| **AppleAdMobPlugin** | Реклама Google AdMob |
| **AppleAdvertisementPlugin** | Система рекламы |
| **AppleAmazonPlugin** | Интеграция Amazon |
| **AppleAmplitudePlugin** | Аналитика Amplitude |
| **AppleAppLovinPlugin** | Реклама AppLovin |
| **AppleAppTrackingPlugin** | App Tracking Transparency |
| **AppleDatadogPlugin** | Мониторинг Datadog |
| **AppleDevToDevPlugin** | Аналитика DevToDev |
| **AppleFacebookPlugin** | Facebook SDK |
| **AppleFirebaseAnalyticsPlugin** | Firebase Analytics |
| **AppleFirebaseCrashlyticsPlugin** | Firebase Crashlytics |
| **AppleFirebaseMessagingPlugin** | Firebase Cloud Messaging |
| **AppleFirebasePerformanceMonitoringPlugin** | Firebase Performance |
| **AppleFirebasePlugin** | Firebase Core |
| **AppleFirebaseRemoteConfigPlugin** | Firebase Remote Config |
| **AppleGameCenterPlugin** | Game Center |
| **AppleHelpshiftPlugin** | Поддержка Helpshift |
| **AppleMARSDKPlugin** | MAR SDK |
| **AppleNativePythonPlugin** | Python для Apple |
| **AppleOneSignalPlugin** | Push-уведомления OneSignal |
| **AppleSentryPlugin** | Мониторинг ошибок Sentry |
| **AppleSKAdNetworkPlugin** | SKAdNetwork |
| **AppleStoreInAppPurchasePlugin** | Покупки в приложении (StoreKit) |
| **AppleStoreReviewPlugin** | Запрос отзыва в App Store |
| **AppleUserMessagingPlatformPlugin** | Google UMP (Consent) |
| **AppleUserNotificationCenterPlugin** | Локальные уведомления |

---

## Windows-платформы

| Плагин | Описание |
|--------|----------|
| **Win32AntifreezeMonitorPlugin** | Мониторинг зависаний приложения |
| **Win32CriticalErrorsMonitorPlugin** | Перехват критических ошибок Windows |
| **Win32FindPython3Plugin** | Поиск установленного Python 3 |
| **Win32SentryPlugin** | Мониторинг ошибок Sentry |
| **Win32SocketPlugin** | Сокеты Winsock |
| **Win32XlsExportPlugin** | Экспорт в формат XLS |

---

## Android-платформы

| Плагин | Описание |
|--------|----------|
| **AndroidNativePythonPlugin** | Python для Android |

---

## Прочие

| Плагин | Описание |
|--------|----------|
| **FEPlugin** | FE (Flash-подобный) рендеринг |
| **CachalotPlugin** | Система кеширования |
| **AreaOfInterestPlugin** | Область интереса (LOD, стриминг) |
| **PosixSocketPlugin** | POSIX-сокеты |
| **SteamPlugin** | Интеграция Steamworks SDK |

---

## См. также

* [Architecture](Architecture) — обзор архитектуры
* [Services](Services) — сервисная система
* [Frameworks](Frameworks) — высокоуровневые фреймворки
