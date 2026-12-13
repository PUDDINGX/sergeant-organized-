SERGEANT-ORGANIZED — Android project, версия 1.0

Это Android-проект-оболочка WebView для существующего офлайн-органайзера.
Название приложения: SERGEANT-ORGANIZED
Пакет: com.sergeant.organized
Язык интерфейса: русский
Дизайн: тёмный военный
Хранение: localStorage внутри приложения (данные остаются на устройстве при обычном закрытии приложения).

КАК СОБРАТЬ APK НА ANDROID:
1. Установите AndroidIDE из официального источника проекта.
2. Распакуйте этот ZIP в память телефона.
3. В AndroidIDE выберите Open project и укажите папку SERGEANT-ORGANIZED.
4. Дождитесь загрузки Gradle-зависимостей и Android SDK Platform 35.
5. Выполните Gradle task :app:assembleDebug.
6. APK будет создан в app/build/outputs/apk/debug/app-debug.apk.

ЛИБО НА КОМПЬЮТЕРЕ:
Откройте папку проекта в Android Studio и выполните Build > Build APK(s).

Важно:
- В текущей среде Android SDK/Android build-tools отсутствуют, поэтому готовый бинарный APK здесь не собран.
- Проект требует Android SDK Platform 35 и Android Gradle Plugin 8.6.1; Gradle должен быть доступен через AndroidIDE/Android Studio.
- Данные хранятся локально в WebView. Очистка данных приложения или удаление приложения может удалить записи. Используйте встроенный экспорт резервной копии.
- Не храните в приложении сведения ограниченного доступа и реальные чувствительные персональные данные без соответствующего разрешения.
