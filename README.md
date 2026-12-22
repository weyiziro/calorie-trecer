# Calorie Tracker - Android App

Приложение для подсчета калорий с поддержкой:
- **Google Sign-In** авторизации
- **Настройки профиля**: пол, рост, вес, возраст (от 14 лет), уровень активности
- **Голосовой ввод** еды (распознавание речи)
- **Текстовый поиск** продуктов
- **Ручной ввод** калорий и веса
- **Health Connect** интеграция для синхронизации с Google Health

## Структура проекта

```
calorie-tracker/
├── app/
│   ├── src/main/
│   │   ├── java/com/calorietracker/
│   │   │   ├── MainActivity.java           # Google Sign-In экран
│   │   │   ├── ProfileSetupActivity.java   # Настройка профиля
│   │   │   ├── FoodLogActivity.java        # Основной экран дневника питания
│   │   │   ├── FoodAdapter.java            # Адаптер для списка еды
│   │   │   └── ManualEntryDialog.java      # Диалог ручного ввода
│   │   ├── res/
│   │   │   ├── layout/                     # XML макеты
│   │   │   ├── values/                     # Строки, цвета, темы
│   │   │   └── drawable/                   # Фоны, кнопки, прогресс-бары
│   │   └── AndroidManifest.xml
│   └── build.gradle.kts
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── google-services.json (НУЖНО НАСТРОИТЬ!)
├── .github/workflows/build-apk.yml         # GitHub Actions сборка
└── .gitignore
```

## Настройка перед сборкой

### 1. Google Sign-In
1. Зайдите в [Google Cloud Console](https://console.cloud.google.com/)
2. Создайте проект или выберите существующий
3. Включите **Google Sign-In API**
4. Создайте OAuth 2.0 клиент для Android (SHA-1 отпечаток ключа подписи)
5. Скачайте `google-services.json` и положите в корень проекта

### 2. Health Connect
- Требуется Android 14+ или установленное приложение Health Connect
- Пользователь должен дать разрешение на запись пищевых данных

## Сборка APK

### Вариант А: GitHub Actions (рекомендую, не требует установки SDK)

**Один раз:**
1. Создайте репозиторий на GitHub
2. Загрузите файлы проекта (см. инструкцию ниже)
3. Добавьте `google-services.json` в репозиторий (или используйте GitHub Secrets)

**Каждый раз при пуше:**
1. Зайдите во вкладку **Actions** → **Build Debug APK** → **Run workflow**
2. Через 2-3 минуты скачайте `app-debug.apk` из **Artifacts**

### Вариант Б: Android Studio
1. Откройте папку проекта
2. Дождитесь синхронизации Gradle
3. Build → Build Bundle(s) / APK(s) → Build APK(s)

### Вариант В: Локально через терминал (требует Android SDK)
```bash
./gradlew assembleDebug
# APK: app/build/outputs/apk/debug/app-debug.apk
```

---

## 📋 Пошаговая инструкция: залить на GitHub и получить APK

### Способ 1: Через терминал (git) — быстрее

```bash
# 1. Зайдите в папку проекта
cd C:\Users\oni58\Downloads\calorie-tracker-project

# 2. Инициализируйте git
git init
git add .
git commit -m "Initial commit: Calorie Tracker Android app"

# 3. Создайте репозиторий на github.com (через сайт: New repository → calorie-tracker)
#    НЕ ставьте галочки "Add README", "Add .gitignore", "Choose a license"

# 4. Привяжите удалённый репозиторий (замените YOUR_USERNAME)
git remote add origin https://github.com/YOUR_USERNAME/calorie-tracker.git
git branch -M main
git push -u origin main

# 5. Добавьте google-services.json (если не хотите коммитить — см. Secrets ниже)
#    Скопируйте ваш google-services.json в корень проекта
git add google-services.json
git commit -m "Add google-services.json"
git push
```

### Способ 2: Через сайт GitHub — если не умеете в терминал

1. Зайдите на **github.com** → **New repository**
2. Имя: `calorie-tracker` → **Create repository**
3. Нажмите **uploading an existing file**
4. Перетащите **ВСЁ содержимое** папки `calorie-tracker-project` (не саму папку, а файлы внутри!)
5. Нажмите **Commit changes**
6. Добавьте `google-services.json`:
   - Либо загрузите его так же через веб-интерфейс
   - Либо (лучше) используйте **Secrets** — см. ниже

---

## 🔐 Как не коммитить google-services.json (используйте GitHub Secrets)

1. В репозитории: **Settings** → **Secrets and variables** → **Actions** → **New repository secret**
2. Добавьте секреты:
   - `GOOGLE_SERVICES_JSON` — всё содержимое вашего `google-services.json` (скопируйте как текст)
3. В `.github/workflows/build-apk.yml` добавьте перед сборкой:

```yaml
      - name: Create google-services.json from secret
        if: env.GOOGLE_SERVICES_JSON != ''
        run: echo "${{ secrets.GOOGLE_SERVICES_JSON }}" > google-services.json
        env:
          GOOGLE_SERVICES_JSON: ${{ secrets.GOOGLE_SERVICES_JSON }}
```

---

## 📥 Как скачать готовый APK

1. Зайдите в репозиторий → вкладка **Actions**
2. Нажмите на последний запуск **Build Debug APK** (зелёная галочка = успех)
3. Внизу в разделе **Artifacts** → нажмите **app-debug-apk**
4. Скачается zip — внутри `app-debug.apk`
5. Перекиньте на телефон → откройте → **Установить**

---

## Особенности реализации

### Расчет калорий
Используется формула **Миффлина-Сан Жеора** (самая точная):
- Мужчины: `10 × вес + 6.25 × рост - 5 × возраст + 5`
- Женщины: `10 × вес + 6.25 × рост - 5 × возраст - 161`

Умножается на коэффициент активности:
- Сидячий: 1.2
- Легкая: 1.375
- Умеренная: 1.55
- Высокая: 1.725
- Очень высокая: 1.9

### Голосовой ввод
Распознает фразы вида: *"куриная грудка 150 грамм"* или *"рис 200г"*
Автоматически извлекает вес и ищет калорийность по ключевым словам.

### Health Connect
Записывает `NutritionRecord` с:
- Названием продукта
- Весом в граммах
- Калориями в ккал

## Требования
- Android 7.0 (API 24) +
- Google Play Services для Sign-In
- Health Connect (Android 14+ или отдельное приложение)