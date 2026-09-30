Diagrama do fluxo de ramificação Gitflow com branches `main`, `release`, `develop`, `feature`, `housekeeping`, `bugfix` e `hotfix`.

```mermaid
gitGraph
    commit id: "Cria a main" tag: "v1.0.0"
    branch release
    checkout release
    commit id: "Cria release" tag: "v1.0.0"
    branch develop
    checkout develop
    commit id: "Cria develop" tag: "v1.0.0"

    checkout release
    commit id: "Inicia feat."
    branch feature
    checkout feature
    commit id: "feature/ex." tag: "v1.1.0"
    checkout develop
    merge feature id: "feature..develop" tag: "v1.1.0"
    checkout release
    merge feature id: "merge release" tag: "1.1.0 (GMUD)"

    checkout release
    commit id: "Inicia housekeep."
    branch housekeeping
    checkout housekeeping
    commit id: "housekeeping/ex." tag: "v1.1.0"
    checkout develop
    merge housekeeping id: "housekeeping..develop" tag: "v1.1.0"
    checkout release
    merge housekeeping id: "housekeeping..release" tag: "v1.1.0"

    commit id: "Inicia bugfix"
    branch bugfix
    checkout bugfix
    commit id: "bugfix/ex." tag: "v1.1.1"
    checkout develop
    merge bugfix id: "bugfix..develop" tag: "v1.1.1"
    checkout release
    merge bugfix id: "bugfix..release" tag: "v1.1.1 (GMUD)"

    checkout main
    merge release id: "Corte p/ main" tag: "v1.1.1 (pós-GMUD)"

    checkout main
    commit id: "Inicia hotfix"
    branch hotfix
    checkout hotfix
    commit id: "hotfix/ex." tag: "v1.1.2"
    checkout develop
    merge hotfix id: "hotfix..develop" tag: "v1.1.2"
    checkout release
    merge hotfix id: "hotfix..release" tag: "v1.1.2 (GMUD)"

    checkout main
    merge release id: "Corte p/ main (hotfix)" tag: "v1.1.2 (pós-GMUD)"
```

> [!NOTE]
> 
> Este diagrama usa a sintaxe `gitGraph` do Mermaid e é melhor visualizado em ferramentas compatíveis (ex.: Obsidian, GitLab, VS Code com extensão Mermaid). Nem sempre o GitHub renderiza `gitGraph` em wikis, por isso o artigo [Gitflow](./Gitflow) usa um diagrama alternativo em ASCII.