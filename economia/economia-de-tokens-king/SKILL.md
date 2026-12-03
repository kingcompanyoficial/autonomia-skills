---
name: economia-de-tokens-king
description: "Economia de tokens sem perder qualidade. Use antes de começar uma tarefa grande, antes de abrir subagentes, ao ligar plugin, conexão ou rotina, ao escolher modelo e esforço, e quando o usuário falar de limite, cota, custo ou 'está gastando muito'."
---

# Economia de tokens

**Regra de uma frase:** use o menor modelo e o menor esforço que ainda entregam o resultado, e prove. Se a prova falhar, suba um degrau e refaça. A qualidade não cai; o que cai é repetição, texto à toa e trabalho no lugar errado.

## 1. O que gasta

Toda sessão e todo subagente começam carregando um peso fixo antes de trabalhar: ferramentas, nomes das ferramentas de cada conexão, arquivos de memória, descrições de agentes e de skills. Cada subagente paga esse peso de novo.

- **Skill ligada** carrega nome e descrição; o conteúdo só entra quando é usada. Poucas são baratas, centenas pesam.
- **Plugin ou conexão** pode trazer muitas ferramentas para toda sessão. Desligue o que não usa.
- **Arquivo em disco** não gasta nada até ser lido.

## 2. Quem faz cada trabalho

| Trabalho | Quem faz |
|---|---|
| Contar, comparar, conferir log, rodar teste | Script, sem modelo |
| Mecânico: listar, formatar, extrair | Modelo pequeno |
| Leitura, pesquisa simples, relatório | Modelo médio |
| Decisão, arquitetura, segurança | Modelo forte |

Dinheiro, segurança, dado de cliente e publicação nunca descem para o modelo mais fraco.

## 3. Hábitos

- Uma missão por sessão. Ao trocar, escreva uma passagem curta em arquivo em vez de arrastar a conversa.
- Leia o recorte necessário, não o arquivo inteiro por hábito. Antes de reler, busque.
- Saída longa de comando vai para arquivo; leia o fim.
- Subagente só quando valer: uma tarefa bem descrita, modelo escolhido e resposta curta.
- Resposta curta no dia a dia. Documento, regra e segurança vão em texto completo.
- Rotina automática: script primeiro, modelo só na exceção. Corte a frequência, nunca a conferência.

## 4. Antes de entregar

1. Isto podia ter sido um script?
2. O modelo e o esforço eram os menores que bastavam?
3. Reli algo sem precisar?
4. A prova do resultado está guardada?
