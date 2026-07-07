# Comandos do GitHub CLI usados neste exercicio

- `gh --version`: mostra a versao instalada do GitHub CLI.
- `gh auth status`: verifica se o usuario esta autenticado e com quais escopos de token.
- `gh repo view {owner}/{repo} --json visibility,name,isPrivate`: consulta metadados do repositorio (nome, visibilidade e se e privado) em formato JSON.
- `gh repo create`: cria um novo repositorio no GitHub a partir do diretorio local.
- `gh pr create`: abre um pull request a partir da branch atual.
