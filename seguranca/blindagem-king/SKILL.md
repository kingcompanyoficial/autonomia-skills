---
name: blindagem-king
description: "10 portões de segurança. Ao criar, alterar, revisar ou publicar app/site/SaaS com login, pagamento, banco, webhook, API ou dado de cliente; sempre com dinheiro, Open Finance, WhatsApp ou dado pessoal; auditoria de segurança, 'está seguro?', vazamento de chave, permissão de banco, ataque."
---

# KING · Blindagem de aplicação

Dez portões. Nenhum deles é opinião: cada um passa, falha ou é declarado não aplicável **com prova**. Aplicação que lida com dinheiro, dado financeiro ou dado pessoal não é publicada com portão aberto.

**Acione sozinho**, sem esperar o dono do projeto pedir.

## Quando entra

Qualquer tarefa que crie, altere, revise ou publique aplicação com **login, pagamento, banco, webhook, API ou dado de cliente**. Se tem dinheiro ou dado financeiro no meio, entra sempre, inclusive em mudança pequena, porque é a mudança pequena que abre o buraco.

## Antes de tocar em qualquer arquivo

**Versione primeiro.** Confirme que a árvore está limpa e commitada, e que o commit está no GitHub. Trabalhe em galho próprio (por exemplo, com `git worktree`). Correção de segurança sem ponto de retorno é risco novo, não conserto.

Se houver mudança não commitada, mostre ao dono do projeto e pergunte antes de seguir.

## Os dez portões

Leia [o detalhamento de cada protocolo](references/protocolos.md) antes de auditar, ele traz o que procurar, o que é passar, e as falhas típicas em Next.js, Supabase e webhook do WhatsApp. Leia [o contrato de evidência](references/evidencias.md) antes de declarar qualquer portão fechado.

| # | Portão | A pergunta que ele responde |
|---|---|---|
| 1 | **Segredo absoluto** | Alguma chave, secret ou token chega ao navegador? |
| 2 | **Fonte da verdade no back-end** | O servidor confere preço, valor e regra no banco, ou acredita no que o front mandou? |
| 3 | **Dado mínimo** | A resposta carrega só o que a tela precisa, ou o objeto inteiro do usuário? |
| 4 | **Sanitização de entrada** | Toda entrada, formulário, webhook, áudio, texto, é validada antes de virar consulta ou HTML? |
| 5 | **Autenticação no back-end** | A rota protegida se defende sozinha, ou confia na tela que a escondeu? |
| 6 | **Log de auditoria** | Login falho, força bruta e requisição anômala deixam rastro? |
| 7 | **Rate limit** | Login, cadastro e webhook aguentam quem insiste? |
| 8 | **CORS estrito** | Só o domínio oficial e o localhost de desenvolvimento falam com a API? |
| 9 | **Row Level Security** | Um usuário consegue ler ou alterar a linha de outro? |
| 10 | **Sessão e token** | Sessão expira, e o logout mata o refresh token no servidor? |

## Fluxo

### 1. Fixar o alvo
Projeto, ambiente, revisão exata (commit), domínios oficiais, banco e provedores envolvidos. Diretório atual não prova alvo.

### 2. Contar antes de classificar
Inventário verificável antes de qualquer julgamento: rotas de API · telas · formulários · webhooks · tabelas · provedores externos · variáveis de ambiente · pontos onde entra dinheiro. **Diga os números.** Busca textual localiza candidato, não prova ausência.

### 3. Auditar portão por portão
Para cada um: `APLICÁVEL`, `N/A COMPROVADO` ou `BLOQUEADO`, com arquivo, linha, rota ou consulta que sustenta. Dúvida razoável manda investigar, nunca marcar N/A.

### 4. Corrigir com a menor mudança segura
Um portão por commit, com mensagem que diz o que fechou. Não reescreva área não relacionada no meio de uma correção de segurança, isso esconde o conserto no meio do barulho.

### 5. Provar
Reteste cada correção e traga evidência: requisição recusada, 401, 429, política negando a linha do vizinho, print, log. Sem prova, o portão continua aberto.

### 6. Portão de saída
Estados finais, e só estes: `PASSOU` · `CORRIGIDO` · `N/A COMPROVADO` · `BLOQUEADO` · `FALHOU`.

Só declare a aplicação blindada quando todo portão aplicável estiver em `PASSOU` ou `CORRIGIDO`, nenhum em `FALHOU` ou `BLOQUEADO`, e cada um com evidência ligada.

## O que nunca se faz aqui

- **Nunca escreva uma chave, secret ou token na resposta, no log, no commit ou no relatório.** Ao achar um segredo exposto, diga onde está e que precisa ser **rotacionado**, nunca reproduza o valor.
- **Chave vazada é chave morta.** Tirar do código não basta: quem viu, viu. O segredo precisa ser trocado no provedor, e isso é decisão e ação do dono do projeto.
- Não mexa em produção, não rode ataque contra domínio de terceiro e não apague dado.
- Não invente nome de função, flag, header ou política. Confirme na documentação oficial do provedor antes de implementar, nome errado que parece certo custa mais caro que "não sei".

## Saída obrigatória

1. Alvo, commit e data.
2. Inventário com contagens.
3. Tabela dos dez portões: escopo · evidência inicial · mudança · evidência final · estado.
4. Vulnerabilidades encontradas, em ordem de gravidade, cada uma com o caminho de exploração.
5. Arquivos alterados e por quê.
6. O que ficou por fazer, com o motivo.
7. `Resposta Clara · Nível de Confiança · Ressalvas Principais` (três linhas finais: o que foi comprovado, nota de 0 a 1 e o que ficou sem conferir).
