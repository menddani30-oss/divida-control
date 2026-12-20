# Dívida Control — GitHub Pages

O aplicativo principal está em um único arquivo autocontido: `index.html` (HTML, CSS e JavaScript embutidos). O manifesto e os dois ícones PNG são arquivos de apoio para a instalação como PWA.

## Publicar manualmente

1. Extraia o ZIP e coloque o conteúdo na raiz do repositório GitHub, mantendo a pasta `icons/`.
2. No repositório, abra **Settings → Pages**.
3. Em **Build and deployment**, escolha **Deploy from a branch**, selecione a branch desejada e a pasta **/(root)**, e salve.

Os caminhos são relativos, então funcionam também em repositórios de projeto. Os registros continuam armazenados localmente neste navegador/dispositivo; faça backups pelo próprio app.


## Atualizações no app

O botão **Atualiza** recarrega a versão que já está publicada e evita reutilizar a URL em cache. Para disponibilizar novas funções, publique manualmente os arquivos atualizados no GitHub Pages; o botão não publica alterações por conta própria.
