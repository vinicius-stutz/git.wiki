# Dicas de Git
GIT (version control) tips and tricks.

## Principais comandos
### Inserir nome de usuário e e-mail
```
git config --global user.name "John Doe"
```

```
git config --global user.email johndoe@example.com
```

### Iniciar um projeto
```
git init
```

### Clonar (copiar) um repositório remoto
```
git clone <URL>
```

### Criar, listar ou deletar ramificações (branches)
Para criar um novo branch, execute o comando:
```
git branch
```

Caso deseje ver as ramificações, digite:
```
git branch --list
```

E para excluir uma branch, existe o comando:
```
git branch -d
```
### Alternar entre as branches
O comando Git checkout é o que permite sair de uma ramificação e acessar uma outra para realizar a alteração planejada.
```
git checkout
```

Para criar e mudar de branch, utilize o atalho com o parâmetro -b.
```
git checkout -b <nome-da-branch>
```

### Incluir no próximo commit
Adicionar um único arquivo:
```
git add
```

Adicionar todos os arquivos:
```
git add -A
```

### Definir o ponto de verificação (commit)
```
git commit -m "mensagem explicando a mudança no código"
```

### Remover arquivos
```
git rm -f <arquivo>
```

### Saber a situação dos arquivos
```
git status
```

### Detalhar os dados de monitoramento
```
git diff
```

### Enviar os commits
```
git push
```

Se a branch for recém-criada, será necessário realizar o upload da ramificação executando:
```
git push -u origin
```

### Pegar e aplicar as alterações
```
git pull
```

### Log
Para a maioria dos casos os comandos `git log` ou `git log --oneline` atenderão. Para informações mais completas, utilize os comandos abaixo:

```
gitk --all
```

```
git log --graph --color --decorate --oneline --all
```

### Desfazer alterações
É uma ação segura para excluir uma alteração feita no repositório (local ou remoto).
```
git revert 'número do hash'
```

OBS: O número do hash pode ser conferido por meio dos comandos de _log_.

### Desfazer modificações permanentes
Além do revert, há também o comando de exclusão reset. Porém, esse último não pode ser desfeito caso seja aplicado. Atenção na hora de executá-lo!
```
git reset --hard HEAD~1
```

### Mesclar (merge)
Ação executada para mesclar todas as ramificações no repositório local após o seu desenvolvimento funcionar do jeito desejado.
```
git merge
```

### Trocar a URL do repositório local
`git remote set-url origin new.git.url/here`

OBS: A ação recomendada, a ideal, é realizar o _merge_ por meio de uma solicitação de _pull request_, dentro da ferramenta de versionamento.

### Arquivos remotos com nomes muito grandes
`git config --system core.longpaths true`

## Revisão
Vamos revisar, com exemplos, os principais comandos do git:
```
git checkout remotes/origin/branch-name
git checkout develop
git checkout -b feature/xxx (criar branch)
git push origin <feature/xxx> (enviar branch p/ remote)
git branch -d feature/xxx (deletar branch)
git fetch -v --progress origin
git fetch --all
git pull -v --progress --no-rebase origin
git pull --all
git add *
git commit -m "comentarios"
git push --progress origin branch
git merge --abort
git reset --hard HEAD
```

## Amplie seu conhecimento
- [Git Submodules para Leigos](./Git-Submodule-para-Leigos)

## Referências
- https://try.github.io/
- http://firstaidgit.io/
- https://www.atlassian.com/git
- https://docs.gitlab.com/ee/gitlab-basics/start-using-git.html
- http://rogerdudler.github.io/git-guide/index.pt_BR.html
- https://services.github.com/on-demand/downloads/pt_BR/github-git-cheat-sheet/

### Git Flow
- https://danielkummer.github.io/git-flow-cheatsheet/index.pt_BR.html
- https://guides.github.com/introduction/flow/
