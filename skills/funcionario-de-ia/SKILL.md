---
name: funcionario-de-ia
description: Monta o seu primeiro funcionário de IA a partir de uma tarefa que você repete. Entrevista você, escreve a ficha (cargo, meta, prazo, ferramentas e cerca), cria a skill com as referências, roda o teste da recriação, deixa o ESTADO.md e o relatório prontos e sugere a tarefa agendada. Use quando eu disser "monta o meu primeiro funcionário", "quero delegar isso", "cria um agente pra essa tarefa", "transforma isso num funcionário de IA" ou reclamar que faço a mesma tarefa toda semana.
---

# Funcionário de IA (presente do canal Manoel Thiago)

Objetivo: sair com UM funcionário de IA que faz uma tarefa repetida sozinho, no seu padrão, dentro de uma cerca clara.

## 1. Entrevista (uma pergunta por vez, linguagem simples)
1. Qual tarefa mais rouba o seu tempo toda semana?
2. Como é o resultado perfeito? Peça de 3 a 5 exemplos reais que deram certo (links, arquivos ou textos).
3. Qual é a meta em número? (ex.: 3 cortes por dia, 1 relatório por semana)
4. Qual é o prazo? (ex.: até 07:00 todo dia)
5. Quais ferramentas e pastas ele pode usar?
6. O que ele NUNCA pode fazer sem perguntar? (sugira: gastar dinheiro, mexer em senha, falar em seu nome com cliente novo, publicar nas 2 primeiras semanas)

## 2. A ficha (5 linhas)
Crie `FICHA.md` na pasta do projeto:
```
Cargo: ...
Meta: ... (em número)
Prazo: ...
Ferramentas: ...
Cerca: nunca ... sem perguntar
```

## 3. Ensinar com referência
- Crie a pasta `referencias/` e guarde os exemplos.
- Estude cada exemplo e escreva `specs/` com o que faz ele ser bom (estrutura, tom, cores, ritmo, regras).
- Regra fixa: produto citado aparece em foto real; marca aparece com logo oficial; nada de ícone genérico.

## 4. Virar skill
- Pasta `skills/<cargo-em-minusculo-com-hifen>/SKILL.md` com `name`, `description` (quando usar, com as palavras que a pessoa fala) e o passo a passo numerado, curto, como para um estagiário.

## 5. Teste da recriação (período de experiência)
- Antes de pedir trabalho novo, peça para recriar um dos exemplos de referência.
- Mostre lado a lado. Se a pessoa não souber dizer qual é o original, passou. Se souber, escreva a diferença nas specs e repita (até 3 rodadas).

## 6. Mesa de trabalho e memória
- Tudo fica numa pasta só do funcionário.
- `ESTADO.md`: ao parar no meio, escreva o que foi feito, o que falta e o próximo passo. A próxima rodada lê este arquivo primeiro.
- Correção recebida vira linha escrita na skill. Erro corrigido não se repete.

## 7. Relatório de 4 linhas (fim de cada rodada)
O que fiz · o que deu certo · o que travou · o que faço amanhã.

## 8. Liberdade em degraus
Degrau 1: só rascunho. Degrau 2: faz e a pessoa aprova. Degrau 3: faz e só avisa.
Sobe um degrau depois de 3 rodadas seguidas sem correção importante. Errou feio: desce um.

## 9. Rotina agendada
Sugira a tarefa agendada (nome no padrão `REDE · VERBO o quê · roda HH:MM`), com o pedido: "leia FICHA.md e ESTADO.md, use a skill <nome> e entregue a meta até o prazo". Uma tarefa pesada por vez.

## Entrega
Mostre: a ficha, a árvore de pastas, a skill criada, o resultado do teste e a tarefa sugerida.
