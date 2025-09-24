# Desafio Onfly -- Gerador Aleatório no n8n

Este projeto é um **workflow do n8n** que recebe valores mínimo e
máximo, gera um número aleatório e exibe uma interface HTML interativa
para o usuário.

------------------------------------------------------------------------

## 1️⃣ Instalação das dependências

### Usando Docker

O n8n já possui imagem oficial no Docker Hub.

``` bash
# 1. Crie um diretório para persistência
mkdir n8n && cd n8n

# 2. Crie um arquivo .env com variáveis mínimas
cat <<EOF > .env
N8N_BASIC_AUTH_ACTIVE=true
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD=senha123
EOF

# 3. Suba o n8n
docker run -it --rm   --name n8n   -p 5678:5678   -v $(pwd)/.n8n:/home/node/.n8n   --env-file .env   n8nio/n8n
```

Acesse em http://localhost:5678

------------------------------------------------------------------------

## 2️⃣ Executando o serviço localmente

1.  Faça login no n8n (http://localhost:5678).\
2.  Clique em **Workflows → Import from file**.\
3.  Carregue o arquivo `Desafio Onfly.json`.\
4.  Clique em **Activate** ou **Execute Workflow** para testar.

------------------------------------------------------------------------

## 3️⃣ Configuração do ambiente

-   **Variáveis de ambiente**:
    -   `N8N_BASIC_AUTH_ACTIVE` = true (ativa login)\
    -   `N8N_BASIC_AUTH_USER` = admin\
    -   `N8N_BASIC_AUTH_PASSWORD` = senha123
-   **Banco de dados**: não é necessário para este desafio (usa SQLite
    interno do n8n).

------------------------------------------------------------------------

## 4️⃣ Executando os testes

1.  Na aba "Executar" do n8n clique em **Execute Workflow**.\
2.  O node **Code** irá gerar valores aleatórios entre `min` e `max`.\
3.  O node **HTML** exibirá a página com:
    -   Campos para alterar Min e Max.\
    -   Botão "Gerar número" que gera novos números no navegador.

Você pode ver o retorno JSON também, com:

``` json
{
  "randomNumber": {
    "min": 1,
    "max": 100,
    "result": 57
  },
  "timestamp": "2025-09-24T20:00:00.000Z"
}
```

------------------------------------------------------------------------

## 5️⃣ Informações adicionais

-   O HTML já vem com **fallback**:
    -   Tenta buscar número de um endpoint JSON.\
    -   Se falhar, gera localmente no navegador.
-   Para adaptar o endpoint JSON, altere no script:

``` js
// ajustar este caminho se você criar um webhook JSON específico (ex: /random-api)
const apiUrl = window.location.href.replace(/\?.*$/, '') + '?json=1';
```

-   Não precisa instalar dependências externas além do n8n.
