# Обо мне
### Embedded (ESP32) & Mobile (Android / KMP) Developer

Разработчик на стыке **Embedded / IoT** и **мобильной разработки**. Проектирую чистую архитектуру, настраиваю многопоточные и реактивные потоки данных — от прошивок микроконтроллеров на чистом C до кроссплатформенных мобильных приложений на Kotlin.

Сейчас активно развиваюсь в направлении Embedded: пишу прошивки на базе **ESP-IDF** и **FreeRTOS**, работаю с беспроводными стеками (BLE, Wi-Fi OTA) и аппаратной периферией.

---

### 🛠️ Технологический стек и инструменты

**Embedded & IoT:**
- **Языки и фреймворки:** C (C11), ESP-IDF, FreeRTOS (Tasks, Queues, Event Groups)
- **Железо и периферия:** ESP32, GPIO, аппаратный ШИМ (LEDC), драйверы двигателей (L298N), NVS Flash
- **Связь и протоколы:** BLE (NimBLE, GATT), Wi-Fi (STA), HTTP/HTTPS OTA-обновления

**Mobile (Android / Kotlin Multiplatform):**
- **Языки:** Kotlin
- **Архитектура и Асинхронность:** MVVM, Clean Architecture, Coroutines, Kotlin Flow, основы RxJava 2 (Single, Observable, Schedulers)
- **DI и Jetpack:** Dagger Hilt, Koin, Room DB, WorkManager, Jetpack Navigation, DataStore, Multiplatform Settings
- **Интерфейс (UI):** Jetpack Compose, Compose Multiplatform, View System (XML, Фрагменты)
- **Сеть и Real-time:** WebSockets (WSS), Retrofit, OkHttp, Ktor HttpClient

**Общие инструменты:** Git (Gitflow), CI/CD (GitHub Actions), Android Profiler, Unit-тестирование

---

### 🚀 Ключевые проекты в профиле

- **[my_car]([https://github.com](https://github.com/Alekspa1/my_car))** — прошивка для радиоуправляемой платформы на базе **ESP32** и драйвера моторов **L298N**.
  - **Что внутри:** чистый C, ESP-IDF, FreeRTOS. Реализовано управление приводами по BLE (NimBLE) через компактный бинарный протокол, независимый аппаратный ШИМ (20 кГц для моторов, 5 кГц для индикации) и фоновое обновление прошивки по воздуху (Wi-Fi OTA) с проверкой версий. В разработке — клиентский пульт управления на KMP.

- **[FOCUS-KMP](https://github.com/Alekspa1/FOCUS-KMP)** — менеджер задач, переведенный на архитектуру **Kotlin Multiplatform**.
  - **Что внутри:** MVVM + Clean Architecture, локальное кэширование в Room (Offline-First), Multiplatform Settings и реактивный UI на Compose Multiplatform + Kotlin Flow.

---

### 📫 Как со мной связаться:
- **Email:** [apereverzev47@gmail.com](mailto:apereverzev47@gmail.com)
- **Telegram:** [@n_zadan](https://t.me)
