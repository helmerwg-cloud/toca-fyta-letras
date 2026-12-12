# Toca Fyta Letras (Android)

Projeto pronto para gerar o arquivo `.apk` do **Toca Fyta Letras** direto no **github.com** (sem precisar instalar o Android Studio no computador), mantendo a tela ligada no palco e o controle pelo pedal **M-VAVE Chocolate** para passar **páginas** e **pastas**.

## Passo a passo no github.com

1. Crie uma conta (se ainda não tiver) e acesse **github.com**.
2. Clique no botão **`+`** (no canto superior direito) e escolha **New repository**.
3. Dê o nome `toca-fyta-letras-android`, marque **Public** ou **Private** e clique em **Create repository**.
4. Extraia o arquivo `.zip` deste projeto no seu computador.
5. Na página do repositório criado no GitHub, clique em **uploading an existing file** (ou **Add file > Upload files**).
6. Arraste **todos os arquivos e pastas** de dentro de `toca-fyta-letras-android` (incluindo a pasta oculta `.github`, `app`, `build.gradle.kts`, `settings.gradle.kts`, `gradle.properties`) e clique em **Commit changes**.
7. Vá na aba **Actions** no topo do repositório:
   - Se a compilação não iniciar sozinha, clique em **Build Toca Fyta Letras APK** e depois em **Run workflow**.
8. Aguarde cerca de 2 a 4 minutos até o workflow ficar com um **visto verde**.
9. Clique no workflow concluído e, na seção **Artifacts**, baixe **`Toca-Fyta-Letras-APK`**.
10. Extraia o `.zip` baixado, envie o **`app-debug.apk`** para o celular Android e toque nele para instalar.
