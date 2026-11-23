# Gold Family — projeto Android novo

Este pacote contém a aplicação web completa e a configuração para gerar um APK Android através do GitHub Actions.

## Conteúdo
- `www/index.html`: aplicação Gold Family completa, com os dados e funcionalidades incorporados na versão de origem.
- `www/gold-family-icon.svg`: símbolo vermelho.
- `www/manifest.webmanifest` e `www/sw.js`: suporte PWA.
- `resources/icon.png`: imagem quadrada de origem para o ícone Android.
- `package.json` e `capacitor.config.ts`: configuração Capacitor.
- `.github/workflows/android.yml`: compilação automática do APK.

## Criar o repositório
1. No GitHub, cria um repositório novo chamado `gold-family-novo`.
2. Escolhe **Public** ou **Private** conforme preferires; não inicializes com README, licença ou `.gitignore`.
3. Descompacta este ZIP e envia o conteúdo da pasta para a raiz do repositório, mantendo as pastas `www` e `.github`.
4. Abre o separador **Actions**. O fluxo **Android APK** inicia automaticamente após o envio.
5. Quando terminar com sucesso, abre a execução, desce até **Artifacts** e descarrega `Gold-Family-debug-APK`.
6. Extrai o ZIP do artefacto e instala o ficheiro `.apk` no telemóvel.

## Compilação
O GitHub Actions instala Node.js, Java, dependências, cria o projeto Android com Capacitor, gera os recursos do ícone e compila um APK debug.

## Nota sobre instalação
O identificador Android é `pt.goldfamily.app`. Se já existir no telemóvel uma aplicação com o mesmo identificador mas assinada com outra chave, o Android poderá impedir a atualização direta. Nesse caso, será necessário decidir como migrar antes de desinstalar a versão anterior, para não perder dados locais.
