# Checklist: testar e migrar para o Gemini Helium sem quebrar a sua produção

Do vídeo de 19/12/2026 do canal Manoel Thiago no YouTube. Grátis, copia e usa.

Números citados: blog oficial do Google, 18/12/2026 (blog.google, "Introducing Gemini Helium"). São números do próprio Google: meça na sua tarefa.

## Prompt pronto (cola no Gemini, no Claude ou no ChatGPT)

```
Quero testar se vale trocar o modelo que eu uso hoje pelo Gemini Helium na minha produção de conteúdo.
Me guie passo a passo, uma etapa por vez, e espere eu responder antes de seguir:
1. Me ajude a escolher 3 prompts reais da minha rotina (ex.: roteiro de Reel, legenda, resumo de vídeo).
2. Para cada prompt, me diga qual nível de pensamento usar no Helium (minimal, low, medium, high ou xhigh) e por quê.
3. Monte uma tabela para eu anotar, nos dois modelos: tempo até responder, tokens de saída e nota de qualidade de 0 a 10.
4. Depois que eu colar os resultados, compare e me diga se vale migrar, tarefa por tarefa.
5. Me lembre de testar tom, formato da resposta, um texto longo e a cota durante 1 semana antes de migrar de vez.
```

## As 8 etapas do teste

- [ ] 1. Abrir o Google AI Studio (aistudio.google.com) com a conta do Google
- [ ] 2. No seletor de modelo, escolher **Gemini Helium** (id na API: `gemini-helium`)
- [ ] 3. Escolher o nível de pensamento: legenda e resumo = minimal ou low; roteiro = medium; código pesado = high ou xhigh
- [ ] 4. Colar um prompt REAL da sua produção
- [ ] 5. Anotar tempo, tokens de saída e nota de qualidade (0 a 10)
- [ ] 6. Rodar o MESMO prompt no modelo que você usa hoje e comparar lado a lado
- [ ] 7. Se usa agente: testar no Google Antigravity (modelo grande planeja, Helium executa como subagente)
- [ ] 8. Se gostou: trocar o nome do modelo na API, uma tarefa por vez

## Antes de migrar a produção

- [ ] O tom do texto continua o seu?
- [ ] O formato da resposta (lista, JSON) continua o que o seu fluxo espera?
- [ ] Um documento ou roteiro longo sai sem ele se perder?
- [ ] Quantas tarefas cabem na cota durante 1 semana?
- [ ] O modelo antigo ficou guardado como plano B?

## Teste fixo (guarde e rode a cada modelo novo)

| Prompt | Modelo | Tempo | Tokens de saída | Nota 0-10 |
|---|---|---|---|---|
| 01 roteiro de Reel | | | | |
| 02 legenda | | | | |
| 03 resumo de vídeo | | | | |

Canal: youtube.com/@manoelthiagooficial · Instagram: @manoelthiago_
