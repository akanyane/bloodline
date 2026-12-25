# Bloodline

Chat web em tempo real, com salas, escrito em [Blood](https://github.com/anomalyco/blood). O histórico fica em SQLite, pelo `bsqlite`, a implementação de SQLite feita em Blood.

## Rodar

Precisa do Blood 0.0.23 e do Clang 16+.

```sh
blood run
```

Abra http://127.0.0.1:8181. Para gerar o executável: `blood build -o ./bloodline`.

| Variável | Padrão | Uso |
|---|---|---|
| `BLOODLINE_PORT` | `8181` | Porta, só em `127.0.0.1` |
| `BLOODLINE_DB` | `bloodline.db` | Arquivo do banco |

Prefira `127.0.0.1` a `localhost`: o navegador envia para `localhost` os cookies de todos os seus projetos locais e, acima de 8 KB, o servidor recusa a requisição (erro 431).

## Código

| Arquivo | Conteúdo |
|---|---|
| `main.blood` | Configuração e início do servidor |
| `web.blood` | Rotas HTTP e eventos ao vivo (SSE) |
| `store.blood` | Tabelas e consultas |
| `assets.blood` | HTML, CSS e JavaScript da página |
| `web_tests.blood` | Testes |

## Limites

Não há login: qualquer pessoa com acesso pode usar qualquer nome. Não exponha o servidor à internet assim.
