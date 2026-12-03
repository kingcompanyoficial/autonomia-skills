# Prompt para a sua IA instalar as skills

Funciona em um agente que consegue ler e copiar arquivos no seu computador, como o Claude Code ou o Codex. No chat comum do navegador não funciona.

Copie tudo o que está na caixa e cole na sua IA:

```text
Quero instalar skills deste repositório: https://github.com/kingcompanyoficial/autonomia-skills

Faça em português, com palavras simples, nesta ordem:

1. Baixe o repositório para uma pasta nova e temporária (git clone, ou o ZIP se não houver git). Antes de baixar, me diga o endereço e a pasta.
2. Leia o README.md. Não execute nenhum script do repositório e não instale nenhum programa sem me perguntar.
3. Descubra onde a SUA ferramenta guarda skills, pela documentação dela. No Claude Code é ~/.claude/skills/. Se não tiver certeza, me diga e pare.
4. Pergunte o que eu quero instalar:
   a) Iniciante (recomendado): brainstorming, writing-plans, design-taste-frontend, criar-infoproduto e economia-de-tokens-king
   b) Uma área: método, design, infoproduto, memória, segurança, tráfego, economia ou começar
   c) Tudo
5. Antes de copiar, leia o SKILL.md de cada skill escolhida e me avise, em uma linha cada, se ela roda script, acessa a internet ou publica alguma coisa.
6. Mostre a lista do que vai copiar e para onde. Espere o meu "sim".
7. Copie a pasta inteira de cada skill (a que tem o SKILL.md diretamente dentro), uma pasta por skill. Nunca copie as pastas agrupadoras, como metodo/superpowers. Se já existir uma skill com o mesmo nome, não substitua sem me perguntar.
8. Confira que cada skill copiada tem o SKILL.md no lugar certo, me diga quantas instalou e como testar. Lembre-me de abrir uma conversa nova.
```
