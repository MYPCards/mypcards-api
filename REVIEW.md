# Guia de revisão

Um revisor lê este arquivo antes de comentar uma mudança. O [AGENTS.md](AGENTS.md) guarda as regras do repositório e o [modelo de pull request](.github/pull_request_template.md) guarda o que cada pull request precisa dizer. Este arquivo lista as falhas que um revisor sempre precisa apontar neste repositório. Mesclar na `main` publica a documentação em https://mypcards.github.io/mypcards-api na hora.

## Aponte como falha

- Um `swagger.yaml` que descreve um caminho, um campo ou um código de erro que a produção não serve. Isso inclui uma mudança que depende de um pull request do `mypcards` que ainda não está em produção, e um caminho que a produção deixou de servir e que continua documentado. Origem: a seção "Pull request correspondente e ordem de merge" do modelo (`.github/pull_request_template.md:19`) e as correções #34 (`a91bb76`, que tirou `/produto/aleatorio`) e #41 (`850b331`).
- Uma mudança que remove um caminho, um campo de schema ou um código de erro sem dizer "quebra" na seção "Quebra a integração?" e sem dizer o que a pessoa que integra precisa fazer. Um caminho removido também precisa levar junto do enum `code` do schema `Error` (`swagger.yaml:745`) cada código que só ele devolvia. Origem: `.github/pull_request_template.md:23` e a correção #34 (`a91bb76`), que removeu `no_product_available` com a rota.
- Um valor novo ou alterado no enum `Jogos` (`swagger.yaml:371`) que não é exatamente o slug que `GET /jogos` devolve em produção. Origem: a correção #25 (`65e9be1`), que corrigiu o slug publicado errado de Weiss Schwarz.
- "MYP" ou "MYP Cards" no feminino em texto que uma pessoa lê: descrição do `swagger.yaml`, `README.md`, título ou corpo do pull request. Escrever "a MYP", "da MYP", "na MYP" ou "pela MYP" é falha. Outro nome que começa com "MYP" segue o próprio substantivo, e uma citação fica como no original. Origem: a regra do `AGENTS.md` e a correção #43 (`e185796`).
- Uma edição à mão em `dist/` ou em `index.html`. Esses arquivos vêm do workflow `Update Swagger UI` (`.github/workflows/update-swagger.yml:24`). Numa atualização do Swagger UI, `dist/swagger-initializer.js` precisa apontar `url` para `swagger.yaml`, `index.html` precisa carregar os arquivos de `dist/` e `swagger-ui.version` precisa trazer a versão nova. Origem: os passos `sed` de `.github/workflows/update-swagger.yml:35` a `:40`.

## Evidência

Para cada falha, cite a linha do `AGENTS.md`, do modelo de pull request ou deste arquivo que a mudança quebra, ou o commit da correção anterior. Diga o arquivo e a linha da mudança.

## Nits

Aponte no máximo 5 nits.

## Não aponte nits em

- `dist/`, o Swagger UI empacotado que o workflow `Update Swagger UI` baixa
- `index.html`, que o mesmo workflow gera
- `swagger-ui.version`
- `LICENSE`
