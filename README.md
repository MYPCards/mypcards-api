# MYP Cards - API

Esse repositório contém toda a informação sobre a API disponibilizada pelo MYP Cards.

A documentação da API está disponível em https://mypcards.github.io/mypcards-api

## Como obter acesso

O histórico de preço exige uma chave no header `X-Api-Token`. Os demais endpoints respondem sem chave, com limites menores (10 requisições por minuto e 300 por dia, por IP, e 20 cartas por lista) e sem imagens nem preço por idioma ou acabamento. Para obter uma chave, faça a solicitação em https://mypcards.com/acesso-api — não é preciso abrir issue neste repositório. Depois da aprovação, você mesmo gera a chave no seu painel de acesso à API.

Todo projeto que usa a API precisa exibir, de forma visível onde os dados aparecem, que eles vêm do MYP Cards, com link para https://mypcards.com.

---

Para saber mais, acesse https://mypcards.com/.
