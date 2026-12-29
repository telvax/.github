# Setup único da automação da org

Todos os workflows já estão prontos; o que falta é **configurar credenciais uma vez**. Depois disso,
traduções, releases, pacotes, site, RFCs e winget rodam sem PAT manual.

## 1. GitHub App (substitui `PACKAGES_TOKEN`, `PAGES_TOKEN` e `AUTO_MERGE_TOKEN`)

1. Em <https://github.com/organizations/telvax/settings/apps/new>, crie a App `telvax-automation`.
2. Permissões de repositório:
   - **Contents**: Read & write
   - **Pull requests**: Read & write
   - **Actions**: Read & write (para `repository_dispatch`)
   - **Metadata**: Read-only (automático)
3. "Where can this GitHub App be installed?": **Only on this organization**.
4. Crie a App, instale em **All repositories** da org e gere uma **private key** (`.pem`).
5. Guarde os secrets de organização (ou em cada repo que usa: `telvax`, `telvax-site`, `telvax/rfcs`):

   ```sh
   gh secret set TELVAX_APP_ID --org telvax --body "<app id>"
   gh secret set TELVAX_APP_PRIVATE_KEY --org telvax --file ./telvax-automation.pem
   ```

   > `gh` precisa do escopo `admin:org` para secrets de organização: `gh auth refresh -h github.com -s admin:org`.
   > Alternativamente, defina os dois secrets em cada um dos três repositórios acima.

6. Com a App ativa, os tokens antigos (`PACKAGES_TOKEN`, `PAGES_TOKEN`, `AUTO_MERGE_TOKEN`) podem ser removidos.
   Todos os workflows usam `telvax/workflows/.github/actions/app-token@main` com fallback para o token antigo
   durante a migração.

## 2. PyPI (uma vez no site do PyPI)

Em <https://pypi.org/manage/account/publishing/>, adicione **trusted publishers** para:

| Projeto | Owner | Repository | Workflow | Environment |
|---|---|---|---|---|
| `telvax-cli` | `telvax` | `telvax` | `release.yml` | `pypi` |
| `telvax` (bindings Python + Jupyter) | `telvax` | `telvax` | `release.yml` | `pypi` |

Depois ligue as variáveis no repo:

```sh
gh variable set PYPI_PUBLISH --repo telvax/telvax --body true
gh variable set PYPI_PUBLISH_BINDINGS --repo telvax/telvax --body true
```

## 3. winget

O job `winget` do `release.yml` abre o PR em `microsoft/winget-pkgs` em releases estáveis quando o secret
`WINGET_TOKEN` existe. Crie um PAT com `public_repo` na conta que mantém o fork de `microsoft/winget-pkgs`:

```sh
gh secret set WINGET_TOKEN --repo telvax/telvax
```

Homebrew (`telvax/homebrew-tap`) e Scoop (`telvax/scoop-bucket`) já foram criados e são publicados
pela App automáticamente a cada release estável.

## 4. Dependabot

O `AUTO_MERGE_TOKEN` (ou um PAT equivalente) precisa estar também em **Settings → Secrets → Dependabot**
de `telvax/telvax` para que os PRs do Dependabot disparem CI e release ao fazerem auto-merge.
