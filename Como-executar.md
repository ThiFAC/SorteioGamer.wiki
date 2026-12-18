# Como Executar

## Requisitos

| Item | Versão |
|---|---|
| Android Studio | Ladybug (2024.2) ou superior |
| JDK | 17 |
| Android SDK | API 35 (compileSdk) |
| Dispositivo | Emulador ou celular com Android 7.0 (API 24) ou superior |

Não é necessário instalar o Gradle: o projeto usa o Gradle Wrapper (`gradlew`).

## Passo a passo

1. Clone o repositório:

   ```bash
   git clone https://github.com/ThiFAC/SorteioGamer.git
   ```

2. Abra a pasta no Android Studio em **File → Open** (não use "Import Project").

3. Aguarde o **Gradle Sync**. Na primeira execução o Gradle baixa as dependências
   (Compose, Room, Navigation, Coil) e o KSP gera as classes do banco.

4. Selecione um emulador em **Device Manager** ou conecte um celular com Depuração USB ativa.

5. Clique em **Run** (Shift + F10).

## Estrutura de pastas

```text
SorteioGamer/
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
└── app/
    ├── build.gradle.kts
    └── src/main/
        ├── AndroidManifest.xml
        ├── java/com/example/sorteiogamer/
        │   ├── MainActivity.kt
        │   ├── data/
        │   │   ├── Game.kt
        │   │   ├── GameDao.kt
        │   │   └── AppDatabase.kt
        │   └── ui/
        │       ├── GameViewModel.kt
        │       ├── theme/Theme.kt
        │       └── screens/
        │           ├── GameListScreen.kt
        │           └── AddGameScreen.kt
        └── res/values/
            ├── strings.xml
            └── themes.xml
```

## Arquivos que NÃO vão para o repositório

`build/`, `.idea/` e `local.properties` são bloqueados pelo `.gitignore`.
O `gradle.properties` **deve** estar versionado, pois contém `android.useAndroidX=true`.

## Gerar o APK de debug

```bash
./gradlew assembleDebug
```

Saída em `app/build/outputs/apk/debug/app-debug.apk`.