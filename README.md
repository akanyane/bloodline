# Bloodline

Chat web em tempo real, com salas e contas, escrito em [Blood](https://github.com/anomalyco/blood). O histórico fica em SQLite, pelo `bsqlite`, a implementação de SQLite feita em Blood.

## Rodar

Precisa do Blood 0.0.23 e do Clang 16+.

```sh
blood build -o ./bloodline
./bloodline
```

Abra http://127.0.0.1:8181 e crie uma conta. Evite `blood run` com senhas reais: ele usa o modo de desenvolvimento, em que o Blood não testa a proteção da criptografia.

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
| `auth.blood` | Contas, senhas e sessões |
| `store.blood` | Tabelas e consultas |
| `assets.blood` | HTML, CSS e JavaScript da página |
| `web_tests.blood` | Testes |

## Contas

- As senhas são guardadas com Argon2id e um sal por conta.
- A sessão dura 30 dias, em um cookie `HttpOnly`. O banco guarda só o hash do token.
- Depois de 5 senhas erradas seguidas, a conta espera 30 segundos.

## Limites

- Qualquer pessoa com acesso ao servidor pode criar uma conta e ler todas as salas.
- Não há recuperação nem troca de senha.
- Não exponha o servidor à internet: ele não usa HTTPS, e a criptografia do Blood ainda não foi auditada.
