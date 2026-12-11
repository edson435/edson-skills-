
name: Build EDSON SKILLS

on:
  workflow_dispatch:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Baixar repositório
        uses: actions/checkout@v4

      - name: Configurar Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Extrair projeto
        run: |
          unzip -o EDSON_SKILLS_OPPO_EDITION_projeto.zip -d extracted

      - name: Configurar Gradle
        uses: gradle/actions/setup-gradle@v4

      - name: Compilar APK
        run: |
          cd extracted/EdsonSkillsAndroid
          gradle assembleDebug

      - name: Salvar APK
        uses: actions/upload-artifact@v4
        with:
          name: EDSON-SKILLS-APK
          path: extracted/EdsonSkillsAndroid/app/build/outputs/apk/debug/app-debug.apk
          if-no-files-found: error
