# Contrato de evidência

Em segurança, "eu corrigi" não vale nada. O que vale é a tentativa recusada. Cada portão só fecha com uma prova do tipo certo.

## O que conta como prova, portão por portão

| Portão | Prova que fecha |
|---|---|
| 1 · Segredo | Varredura do código e do bundle gerado, com a contagem de ocorrências e o resultado zero. Diga onde procurou. |
| 2 · Valor no servidor | Requisição forjada com valor adulterado, e a resposta do servidor cobrando o valor correto ou recusando. |
| 3 · Dado mínimo | O corpo real da resposta da rota, com as colunas que vieram, sem nenhum campo sensível. |
| 4 · Entrada | Requisição com entrada inválida recusada; no webhook, requisição sem assinatura válida recebendo 401. |
| 5 · Autenticação | Chamada à rota protegida sem sessão, e sem a sessão do dono, recebendo 401 e 403. |
| 6 · Log | O registro gravado depois de uma falha de login provocada de propósito. |
| 7 · Rate limit | A sequência de requisições até aparecer o 429. |
| 8 · CORS | Resposta ao *preflight* de uma origem não autorizada, sem o cabeçalho de liberação. |
| 9 · RLS | Dois usuários de teste: o segundo tenta ler e alterar a linha do primeiro e é negado, nas quatro operações. |
| 10 · Sessão | Logout e, depois dele, a tentativa de renovar com o refresh token antigo sendo recusada. |

## Regras de higiene da prova

- **Nunca cole segredo na prova.** Mostre o caminho do arquivo, a linha e o tipo da credencial. O valor não entra em relatório, log, commit nem conversa.
- Dado de cliente real não vira exemplo. Use conta de teste. Se só houver dado real, masque antes de mostrar.
- Toda prova carrega a data e o commit. Prova de ontem não vale para o código de hoje.
- Não conseguiu testar? O estado é `BLOQUEADO` ou `NÃO VERIFICADO`, dizendo o que falta. Nunca rebaixe o critério em silêncio.

## Modelo do relatório final

```
BLINDAGEM, <projeto> · commit <sha> · <data> · ambiente <dev|staging|prod>

INVENTÁRIO
rotas de API: N · telas: N · formulários: N · webhooks: N
tabelas: N · provedores externos: N · variáveis de ambiente: N
pontos onde entra dinheiro: N

PORTÕES
| # | Portão | Estado | Evidência |
|---|---|---|---|
| 1 | Segredo absoluto | CORRIGIDO | ... |
...

VULNERABILIDADES, DA MAIS GRAVE PARA A MENOS
1. <o que é>, <como se explora>, <o que foi feito>, <estado>

ARQUIVOS ALTERADOS
<caminho>, <por quê>

O QUE FICOU DE FORA
<o que>, <por que>, <o que destrava>

AÇÃO QUE DEPENDE DO DONO DO PROJETO
<rotacionar chave X no provedor Y>, nenhum agente faz isso sozinho

Resposta Clara (o que foi comprovado) · Nível de Confiança (0 a 1) · Ressalvas Principais (o que ficou sem conferir)
```

## Depois da blindagem

Portão fechado não é segurança permanente. Rode de novo quando: entrar rota nova, mudar provedor de pagamento, mudar o esquema do banco, abrir integração nova ou antes de cada publicação que mexa em dinheiro ou dado pessoal.

E quando houver tempo e autorização, vá além do checklist com uma revisão de segurança mais profunda (veja a área Segurança do `CATALOGO.md` do repositório). O checklist fecha a porta conhecida; a revisão procura a janela que ninguém viu.
