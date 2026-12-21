NOTAS — projeto Android para gerar o APK

O app se chama "Notas" e usa a imagem enviada como ícone. Ele abre o Minebook local dentro de um WebView Android; as anotações ficam no armazenamento local do app.

GERAR APK PELO CELULAR (GitHub):
1. Extraia este ZIP.
2. No navegador, entre em github.com e crie uma conta ou entre.
3. Crie um repositório novo chamado Notas (pode ser privado).
4. Envie os arquivos e pastas DENTRO desta pasta para a raiz do repositório. Não envie a pasta externa Notas_APK_Projeto como uma subpasta.
5. Abra a aba Actions do repositório.
6. Se aparecer, aceite habilitar GitHub Actions. O workflow "Build Notas APK" inicia após o envio para a branch main. Se não iniciar, em Actions escolha "Build Notas APK" > Run workflow.
7. Quando terminar com sucesso, abra a execução mais recente, desça até Artifacts e baixe "Notas-apk".
8. Extraia o ZIP do artifact. Dentro estará app-debug.apk.
9. No Android, toque no APK e permita a instalação pelo navegador/gerenciador de arquivos se o Android pedir.

ATENÇÃO:
- Este é um APK de depuração (debug), adequado para instalar e testar no seu próprio celular.
- O APK não está pré-compilado dentro deste pacote; o GitHub Actions compila os arquivos.
- Requer internet para enviar o projeto e baixar o APK.
- O app não envia suas anotações para a internet. Os dados ficam localmente no app. Desinstalar o app pode apagar os dados; exporte os textos como backup antes.
