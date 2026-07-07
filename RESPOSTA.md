# Resposta: O que você entendeu dos comandos que acabou de executar?

Durante o exercício, usei o `gh` (GitHub CLI) para autenticar, inspecionar e interagir com um
repositório diretamente pelo terminal, sem precisar abrir o navegador.

- `gh auth status`: esse comando verifica se eu já estou autenticado no GitHub e mostra os detalhes
  da conta ativa (usuário, protocolo usado e os escopos do token, como `repo` e `workflow`). Foi útil
  para confirmar que eu já tinha login válido antes de rodar os outros comandos, já que vários deles
  dependem de autenticação.

- `gh repo view {owner}/{repo} --json visibility,name,isPrivate`: esse comando consulta os metadados
  de um repositório específico e retorna a resposta em formato JSON. Pedi só os campos que me
  interessavam (`visibility`, `name`, `isPrivate`), o que é útil para automatizar checagens — por
  exemplo, confirmar programaticamente que o repositório está público, sem precisar entrar no site.

- `gh repo create --public --source=. --remote=origin --push`: cria um repositório novo no GitHub a
  partir da pasta local, já configurando o remoto `origin` e enviando (`push`) o primeiro commit. Isso
  substitui os passos manuais de criar o repo pelo site, copiar a URL e rodar `git remote add`.

- `gh pr create --title "..." --body "..."`: abre um pull request a partir da branch atual para a
  branch principal, usando o título e a descrição que eu passo como parâmetro. É o equivalente a
  clicar em "Compare & pull request" na interface web, mas direto pelo terminal.

No geral, entendi que o `gh` centraliza no terminal ações que antes exigiriam alternar entre `git` e
o navegador, o que agiliza bastante o fluxo de trabalho, principalmente quando quero automatizar ou
repetir essas ações em scripts.
