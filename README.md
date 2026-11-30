# Site de aniversário

Site estático feito com HTML e CSS. Não precisa instalar dependências nem gerar uma versão de produção.

## Arquivos do site

- `index.html`: página inicial.
- `style.css`: estilos da página.
- `img/fundo-site.png`: imagem usada como fundo.

Mantenha esses caminhos e nomes. O CSS aponta para `img/fundo-site.png` a partir da raiz do projeto.

## Publicar com GitHub Pages

1. Crie um repositório no GitHub. Para um site de projeto, o endereço ficará no formato `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.
2. Envie para a branch `main` os arquivos `index.html`, `style.css`, `img/fundo-site.png` e este `README.md`. Não envie a pasta `.vscode` nem arquivos temporários. O `Pipfile` não é necessário para este site estático.
3. No GitHub, abra o repositório e selecione **Settings → Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**.
5. Selecione a branch `main` e a pasta `/(root)`, depois salve.
6. Aguarde o GitHub concluir a publicação. A página **Settings → Pages** mostra o endereço do site.

Ao atualizar os arquivos publicados e enviar as alterações para `main`, o Pages publica a atualização automaticamente.

## Retirar o site do ar

1. Abra o repositório no GitHub e vá a **Settings → Pages**.
2. Em **Build and deployment**, mude a origem para **Deploy from a branch** e selecione **None**, se essa opção aparecer; ou use **Unpublish site**, se disponível na página.
3. Confirme a alteração. O endereço deixa de servir o site depois que o GitHub concluir a atualização.

Também é possível tornar o repositório privado ou apagá-lo, mas essas ações mudam o acesso e o conteúdo do próprio repositório. Para apenas parar a publicação, desative o GitHub Pages nas configurações.

## Privacidade

O conteúdo publicado pelo GitHub Pages pode ser acessado por qualquer pessoa que tenha o endereço. Revise os arquivos antes de publicar e não inclua senhas, tokens ou chaves privadas.
