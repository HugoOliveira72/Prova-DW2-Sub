# Respostas — Prova Prática Individual de DW2 — Versão C

Nome:
RA:

## R1 (Item 10)

Status da página  /  : 201

Status da API  /api/oficinas  : 404

Explicação:

Ao digitar somente / o que acontece é uma validação, verifica se o usuário está logado,
se não estiver logado, ele direciona para a página de login, ou seja, a requisição de certo. Agora
quando o usuário tenta acessar /api/oficinas sem estar logado, ocorre o erro 404.

## R2 (Item 11)

Status observado: 405 

Explicação: Ao colocar /api/oficinas irá ocorrer um erro, pois não existe uma rota com put que tenha 
/api/oficinas e sim um get, ou seja, os verbos estão errados. Ocasionando no erro.

