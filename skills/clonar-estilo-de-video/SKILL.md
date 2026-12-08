---
name: clonar-estilo-de-video
description: Ensina a IA a recriar o ESTILO visual de um vídeo viral (não a história) e guardar esse estilo numa biblioteca para repetir em todo vídeo novo. Use quando pedir "clona o estilo desse vídeo", "quero vídeos nesse estilo", "estuda esse viral".
---

# Clonar estilo de vídeo (grátis, por Manoel Thiago)

Funciona no Claude (app ou Claude Code) e em qualquer agente que aceite skills.

## 1. Escolha a referência certa
- 3 ou 4 vídeos do MESMO estilo que viralizaram nos últimos 7 dias.
- Salve os links ou os arquivos numa pasta `referencias/`.

## 2. Estude quadro a quadro (o erro que deixa tudo feio)
A IA olha mais ou menos 1 quadro por segundo quando recebe o vídeo inteiro e perde câmera, cor e movimento.
- Extraia os quadros: `ffmpeg -i referencia.mp4 -vf fps=10 quadros/%04d.jpg`
- Peça: "Analise estes quadros e separe numa biblioteca: personagens, cenários, cores (hex), fontes, expressões, movimentos de câmera, transições e duração média de cada cena."

## 3. Monte a biblioteca
Pasta `biblioteca/` com:
- `ESTILO.md`: paleta, fontes, regras do que pode e do que nunca pode.
- `assets/`: personagens, cenários e ícones recriados (nunca copiados).
- `movimento.md`: curvas de animação (ease-in-out, molas) e tempo de cada corte (1 a 1,5 s por cena em vídeo dinâmico).

## 4. Regras fixas
- Sempre conferir a biblioteca antes de criar qualquer cena.
- Sempre voltar aos vídeos de referência originais, nunca a um vídeo que você já gerou (cópia de cópia perde qualidade).
- Nunca copiar a história nem o áudio de ninguém: só o estilo.

## 5. Primeiro vídeo
1. Ideia nova sua (qualquer nicho).
2. Roteiro de ~1 min dividido em cenas de 1 a 1,5 s.
3. A IA monta cena por cena usando só a biblioteca.
4. Compare lado a lado com a referência e peça os ajustes.

## 6. Atualizar
Achou um estilo novo? "Atualize a biblioteca com este vídeo" e a skill aprende sem começar do zero.
