# AutonomIA Skills

Skills para quem está começando a trabalhar com agentes de IA, reunidas pela KING COMPANY para os alunos da comunidade AutonomIA.

Uma skill é uma pasta com um arquivo `SKILL.md` que ensina o agente a fazer uma tarefa do jeito certo.

## Comece por aqui

Não instale tudo de uma vez. Skill demais confunde o agente e gasta tokens. Para o primeiro trabalho:

1. `brainstorming` (Superpowers): pensar antes de fazer
2. `design-taste-frontend` ou `frontend-design`: site sem cara de IA
3. `criar-infoproduto`: o primeiro produto
4. `economia-de-tokens-king`: gastar menos

## Todas as skills

| Área | Skill | Para quê | Autor |
|---|---|---|---|
| Começar | `find-skills` | Achar outras skills | Vercel Labs |
| Começar | `skill-creator` | Criar a sua própria skill | Anthropic |
| Método | Superpowers (15 skills, uma pasta para cada) | Pensar, planejar, testar e revisar | obra |
| Método | `grill-me`, `grilling`, `handoff`, `prototype`, `tdd`, `diagnosing-bugs`, `research`, `codebase-design` | Entrevistar a ideia, testar e passar o bastão | Matt Pocock |
| Método | `karpathy-guidelines` | Programar com menos erro | inspirado em Andrej Karpathy |
| Design | `design-taste-frontend` | Direção de arte | Leonxlnx (Taste Skill) |
| Design | `ui-ux-pro-max` | Cores, fontes e guias de interface | Next Level Builder |
| Design | `frontend-design` | Interface que não parece modelo pronto | Anthropic |
| Design | `efeitos-de-site` | 10 efeitos pedidos pelo nome | KING COMPANY |
| Infoproduto | `criar-infoproduto` | Da ideia à primeira venda | KING COMPANY |
| Infoproduto | `offers`, `copywriting`, `product-marketing` | Oferta e texto de venda | Corey Haines |
| Infoproduto | `humanizer` | Texto com cara de gente | blader |
| Memória | `nenhum-pedido-fica-de-lado`, `releitura-da-conversa` | A IA não esquece pedido | KING COMPANY |
| Segurança | `blindagem-king` | 10 portões antes de publicar | KING COMPANY |
| Tráfego | `king-paid-media-audit` | Auditar anúncios com foco em lucro | KING COMPANY |
| Economia | `economia-de-tokens-king` | Gastar menos sem perder qualidade | KING COMPANY |

Mais opções: [CATALOGO.md](CATALOGO.md).

## Como instalar

**Jeito mais fácil:** peça para a sua IA instalar, com o [prompt pronto](PROMPT-DE-INSTALACAO.md).

**Na mão:**

1. Clique em **Code** e depois em **Download ZIP**. Extraia.
2. Escolha a pasta que tem o `SKILL.md` **diretamente** dentro. Pastas como `metodo/superpowers` ou `metodo/pocock` são só agrupadoras: copie cada subpasta de skill, não a agrupadora.
3. **Claude Code:** copie essa pasta para `~/.claude/skills/` (no Windows, `C:\Users\SEU-USUARIO\.claude\skills\`). Se a pasta `skills` não existir, crie. Abra uma conversa nova.
4. **Outros agentes:** veja na documentação da ferramenta onde ela procura skills.

Superpowers e Matt Pocock também podem ser instalados como plugin pelo repositório do autor, indicado em `ORIGEM.md`. É o jeito recomendado para os Superpowers, porque as skills deles se chamam entre si como `superpowers:nome`.

## Cuidados

- Leia o `SKILL.md` antes de instalar. Algumas skills trazem scripts que rodam no seu computador, usam Node ou Python e acessam a internet (por exemplo, para baixar imagens ou outras skills).
- A `diagnosing-superpowers` lê transcrições das suas conversas e pode propor abrir uma issue **pública** no GitHub do autor. Leia o texto antes de aprovar e não envie nada com dado seu ou de cliente.
- Skill orienta o agente; não garante o resultado.
- Nunca escreva senha ou chave dentro de uma skill.

## Licenças

As skills de terceiros mantêm a origem em `ORIGEM.md` e as licenças originais. Nesta versão, algumas descrições foram encurtadas para o limite de 200 caracteres do app do Claude. O arquivo [LICENSE](LICENSE) vale só para o material marcado como KING COMPANY.
