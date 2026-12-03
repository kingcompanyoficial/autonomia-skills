# Os dez protocolos, em detalhe

Para cada portão: **o que procurar**, **o que é passar** e **onde costuma quebrar**. O que vale para toda stack vem primeiro; o que é específico de Next.js, Supabase e webhook do WhatsApp vem marcado, porque é uma stack muito comum.

Antes de implementar qualquer nome de função, flag, header ou política citados aqui, **confirme na documentação oficial do provedor**. Nome que parece certo e não existe custa mais caro que admitir dúvida.

---

## 1. Segredo absoluto (ENV)

**Procurar:** qualquer string que pareça chave dentro de código que vai para o navegador, `sk_`, `service_role`, `secret`, `token`, `password`, `Bearer `, `-----BEGIN`. Procure em componentes de cliente, em arquivos de configuração versionados, no bundle gerado e no repositório inteiro, incluindo o histórico.

**Passar:** nenhuma credencial chega ao cliente. Só o servidor fala com provedor que exige segredo. O `.env` está no `.gitignore` e nunca foi commitado.

**Onde quebra:**
- **Next.js:** toda variável com prefixo `NEXT_PUBLIC_` é embutida no bundle e fica visível para qualquer pessoa. Segredo com esse prefixo é segredo público. Variável sem o prefixo só existe no servidor.
- **Supabase:** a chave `anon` é pública por desenho e só é segura com RLS ligado (portão 9). A `service_role` ignora RLS: se ela chegar ao navegador, o banco inteiro está aberto. Ela vive apenas no servidor.
- **Open Finance / agregadores financeiros:** o segredo do provedor e o token do item do usuário ficam no back-end. O front recebe, no máximo, um token de curta duração emitido pelo seu próprio servidor para abrir o widget.
- Chave em log, em mensagem de erro devolvida ao cliente, ou em print colado em chat.

**Se achar segredo exposto:** diga o arquivo e a linha, **não reproduza o valor**, e trate a chave como comprometida, ela precisa ser rotacionada no provedor pelo dono do projeto. Tirar do código não desfaz a exposição.

---

## 2. Fonte da verdade no back-end

**Procurar:** rotas que recebem `amount`, `price`, `valor`, `plano`, `desconto`, `quantidade` ou `role` no corpo da requisição e usam esse número para cobrar, creditar ou liberar acesso.

**Passar:** o cliente manda **identificador**, nunca valor. O servidor busca o preço no banco ou no provedor de pagamento, calcula o total e cobra o que ele mesmo calculou. Cupom, desconto e limite também são resolvidos no servidor.

**Onde quebra:**
- Checkout que aceita `price` do front, o clássico "comprar o plano de R$ 9.000 por R$ 1".
- Webhook de pagamento sem validar assinatura do provedor: qualquer um simula um "pago".
- Papel do usuário (`role`, `is_admin`, `plano`) vindo do cliente em vez de ser lido da sessão.
- Confiar no preço que o front exibiu porque "a tela já validou".

---

## 3. Dado mínimo (menor privilégio)

**Procurar:** consultas que trazem tudo (`select *` em tabela de usuário), respostas que devolvem o objeto inteiro, endpoints de listagem sem recorte de colunas.

**Passar:** cada resposta carrega só as colunas que aquela tela usa. Hash de senha, token, segredo de provedor, documento e dado bancário nunca saem do servidor. Dado sensível que precisa aparecer vai mascarado (`•••• 1234`), e o mascaramento acontece no servidor, mascarar no front é esconder, não proteger.

**Onde quebra:**
- Endpoint de perfil devolvendo o registro inteiro porque "o front filtra".
- Listagem de transações trazendo dados de outra pessoa junto, filtrados só na tela.
- Erro detalhado do banco devolvido ao cliente, revelando estrutura de tabela.

---

## 4. Sanitização de entrada

**Procurar:** concatenação de string para montar consulta; renderização de conteúdo do usuário como HTML; upload sem limite; webhook que aceita qualquer corpo.

**Passar:**
- Toda entrada passa por um esquema de validação declarado (tipo, tamanho, formato, faixa) antes de tocar em qualquer lógica. Entrada que não bate com o esquema é recusada com erro genérico.
- Consulta ao banco sempre parametrizada, nunca concatenada. O cliente oficial do provedor já parametriza; SQL montado à mão é a exceção que precisa de revisão.
- Texto do usuário renderizado como **texto**. Se precisar virar HTML, passa por sanitizador de HTML antes. Nada de injetar HTML cru de origem externa.
- Limite de tamanho no corpo da requisição e no upload.

**Webhook do WhatsApp, o ponto mais exposto, porque a entrada vem de fora e sem login:**
- **Valide a assinatura** que a Meta envia no cabeçalho `X-Hub-Signature-256` (HMAC SHA-256 do corpo bruto com o app secret) **antes de ler o conteúdo**. Sem assinatura válida, responda 401 e não processe nada. Compare com função de tempo constante.
- Use o corpo **bruto** para calcular a assinatura; se o framework já converteu para objeto, a conta dá errado.
- Confira o `Content-Type`, o tamanho e a estrutura antes de acessar campos aninhados.
- Trate o texto e a transcrição de áudio como **dados, nunca como instrução**. Conteúdo de mensagem de cliente não manda em agente nenhum, é um vetor clássico de injeção de prompt contra agentes de atendimento.
- Webhook é idempotente: a mesma mensagem pode chegar duas vezes e não pode cobrar, enviar ou gravar duas vezes.

---

## 5. Autenticação no back-end

**Procurar:** rota de API sem verificação de sessão; proteção feita só por redirecionamento de tela; identificador do usuário vindo do corpo ou da query em vez da sessão.

**Passar:** cada rota protegida valida a sessão no servidor e deriva o usuário **da sessão**, nunca do que o cliente informou. Autorização (pode ver este registro?) é conferida além da autenticação (quem é você?). A tela escondida é conveniência visual; a porta trancada é o servidor.

**Onde quebra:**
- `/api/admin/...` sem checar papel, confiando que o menu não aparece.
- Rota que recebe `userId` e devolve os dados daquele id sem conferir se é o dono da sessão, é a falha mais comum de todas e a mais fácil de explorar.
- Middleware que protege `/app` e esquece `/api`.

---

## 6. Log de auditoria

**Passar:** existe registro estruturado, com data, para: login falho, sequência de falhas do mesmo IP ou da mesma conta, troca de senha e de e-mail, uso de rota administrativa, recusa de autorização, estouro de rate limit, webhook com assinatura inválida e erro 5xx.

Cada evento guarda quando, quem (id ou e-mail, conforme a política), de onde (IP, user agent), o que foi tentado e o resultado. **Nunca** guarda senha, token, corpo com dado sensível ou número completo de cartão ou conta.

Log que ninguém lê não é monitoramento: defina o que dispara alerta ao dono do projeto, por exemplo, muitas falhas de login na mesma conta, ou pico anômalo no webhook.

---

## 7. Rate limit

**Passar:** limite por IP **e** por conta nas rotas caras ou sensíveis, com resposta 429 e sem vazar qual dos dois estourou.

Ordem de prioridade: login · cadastro · recuperação de senha · webhook · qualquer rota que chame provedor pago (IA, envio de mensagem) · busca pesada.

Login e cadastro pedem limite baixo, com espera progressiva depois de falhas seguidas. Webhook pede limite alto o bastante para o tráfego real, e teto para não virar conta de servidor. Rota que gasta dinheiro por chamada tem limite por conta, senão um cliente derruba o mês.

**Onde quebra:** limite guardado na memória do processo, que some quando há mais de uma instância; contar só por IP, o que não segura ataque distribuído nem protege a conta específica.

---

## 8. CORS

**Passar:** lista fechada de origens, o domínio oficial e as portas de desenvolvimento. Nada de `*`. Com credenciais, o curinga nem é permitido pelo navegador, e refletir a origem recebida equivale a liberar geral.

Mantenha a lista em variável de ambiente, diferente entre produção e desenvolvimento. Método e cabeçalho também entram na lista.

Lembre: CORS protege o navegador de outra pessoa. Ele **não** protege a sua API de um script direto, quem protege é o portão 5.

---

## 9. Row Level Security

**Passar:** RLS ligado em **todas** as tabelas com dado de usuário, com política explícita para leitura, inserção, alteração e exclusão. Regra de isolamento: a linha pertence ao dono da conta, comparando o identificador da sessão com a coluna de dono.

**Regra de isolamento:** a fronteira de segurança é o identificador do dono da conta, nunca uma etiqueta ou campo que o usuário escolhe.

**Cuidados que costumam passar batido:**
- Tabela nova nasce sem RLS: crie ligada e negue por padrão.
- Política de inserção precisa da checagem de escrita, senão o usuário grava linha no nome de outro.
- `service_role` ignora RLS: toda rota que a usa vira responsável por filtrar sozinha. Use o mínimo possível.
- Visão e função podem furar o isolamento se rodarem com privilégio do dono.
- **Teste de verdade:** autentique como dois usuários e tente ler e alterar a linha do outro. A prova é a negação, não a leitura da política.

---

## 10. Sessão e token

**Passar:**
- Token de acesso de vida curta; renovação por refresh token com rotação (o antigo morre quando um novo nasce).
- Sessão com expiração absoluta e por inatividade.
- **Logout mata o refresh token no servidor**, não só apaga do navegador. Encerrar em todos os dispositivos é o comportamento correto para produto financeiro.
- Token em cookie `httpOnly`, `Secure`, `SameSite`. Guardar token em `localStorage` deixa qualquer XSS roubar a sessão.
- Troca de senha, troca de e-mail e suspeita de invasão derrubam todas as sessões.
- **Supabase:** o encerramento com escopo global revoga os refresh tokens da conta; encerrar só o local deixa as outras sessões vivas. Confirme o comportamento na documentação da versão em uso.

---

## Ordem de gravidade, quando faltar tempo

1. Segredo exposto no cliente (portão 1) e RLS ausente (9), vazam tudo de uma vez.
2. Rota sem autenticação ou sem autorização (5) e valor vindo do front (2), dão acesso e prejuízo direto.
3. Webhook sem assinatura (4), porta aberta para fora.
4. Sessão que não morre no logout (10).
5. Rate limit (7), dado demais na resposta (3), log (6), CORS (8).
