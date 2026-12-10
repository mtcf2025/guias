---
name: criar-skill
description: Transforma uma tarefa que você repete numa skill do Claude, entrevistando você, escrevendo o SKILL.md com nome e descrição nas suas palavras e montando o teste lado a lado. Use quando eu disser "cria uma skill", "transforma isso numa skill", "quero uma skill para...", "vira skill" ou reclamar que explico a mesma coisa toda vez.
---

# Criar skill (presente do canal Manoel Thiago)

Objetivo: sair com uma skill pequena, que abre sozinha na hora certa e que faz a tarefa melhor do que sem ela.

## 1. Entrevista (uma pergunta por vez, linguagem simples)
1. Qual tarefa você repete? Com que frequência?
2. Quais palavras você usa quando pede essa tarefa? (ex.: "capa", "thumb", "legenda", "caption")
3. Como é o resultado perfeito? Peça 1 a 3 exemplos reais que deram certo.
4. Como é um resultado ruim? Peça 1 exemplo que deu errado e o porquê.
5. O que nunca pode acontecer? (regras duras)
6. Precisa de algum modelo, tabela ou arquivo de apoio?

## 2. Escrever a skill
- Pasta com nome curto, minúsculo e com hífen (ex.: `legenda-do-post`).
- `SKILL.md` começa com:
  ```
  ---
  name: <nome-da-pasta>
  description: <o que faz> Use quando eu pedir <as palavras exatas da pergunta 2>.
  ---
  ```
- A descrição é a placa na porta: tem que citar as palavras que a pessoa fala de verdade. Descrição vaga ("ajuda com marketing") faz a skill nunca abrir.
- Corpo: objetivo em 1 frase, passo a passo numerado, regras duras, fiscal (lista do que conferir antes de entregar).
- Exemplos bons em `exemplos/bons/`, ruins em `exemplos/ruins/`, modelos em `modelos/`.
- Uma skill faz UMA coisa. Se a tarefa tem várias partes independentes, sugira várias skills pequenas.
- Nunca coloque senha, chave de API ou dado pessoal dentro da skill.

## 3. Teste lado a lado
1. Escolha uma tarefa real de teste.
2. Faça a tarefa numa conversa COM a skill e noutra SEM a skill.
3. Mostre os dois resultados lado a lado e diga o que melhorou.
4. Se a diferença não for clara, acrescente exemplos ou regras na skill e teste de novo.

## 4. Entregar
- Claude.ai: compacte a pasta em .zip e envie em Configurações > Capacidades > Skills.
- Claude Code: copie a pasta para `~/.claude/skills/`.
- Guarde uma cópia no GitHub ou no Drive.
- Regra de manutenção: cada vez que a IA errar, corrija a skill, não a conversa.
