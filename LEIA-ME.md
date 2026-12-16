# Time Híbrido: app de treino (APK)

Projeto Capacitor que empacota o app (`www/index.html`) como APK Android.

## Opção 1: gerar o APK na nuvem (sem instalar nada)
1. Crie um repositório no GitHub e envie todo o conteúdo desta pasta (inclusive `.github`).
2. Abra a aba **Actions**, escolha **Gerar APK** e clique em **Run workflow**.
3. Quando terminar (uns 5 a 10 minutos), baixe `treino-hibrido-apk` em **Artifacts**. Dentro do zip está o `app-debug.apk`.
4. No celular, abra o APK e permita instalar de fontes desconhecidas.

## Opção 2: gerar no seu computador
Requisitos: Node 18+, JDK 17 e Android Studio (SDK instalado).

    npm install
    npx cap add android
    npx @capacitor/assets generate --android --iconBackgroundColor '#13212B' --splashBackgroundColor '#13212B'
    npx cap sync android
    cd android && ./gradlew assembleDebug

O APK sai em `android/app/build/outputs/apk/debug/app-debug.apk`.

## Observações
- O ícone e a tela de abertura vêm da pasta `assets` (barras das zonas de esforço sobre fundo azul-escuro). Troque os PNGs para mudar a identidade.
- O APK é de depuração (debug): serve para instalar no seu celular, não para a Play Store.
- As fontes vêm do Google Fonts; sem internet, o app usa fontes do sistema.
- Treinos e cargas ficam salvos no aparelho. Use o Backup na aba Zonas para levar os dados a outro aparelho.
