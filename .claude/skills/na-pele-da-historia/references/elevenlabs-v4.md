# Roteiro pronto para o ElevenLabs v4

Regra do Mauro: todo roteiro do canal sai pronto para copiar e colar no ElevenLabs v4, com as tags de voz. Ele não deveria precisar editar nada antes de gerar.

## Como as tags funcionam
- Tag é uma palavra ou expressão **em inglês entre colchetes**, antes do trecho que ela afeta: `[serious] Você tem dezoito anos.`
- A tag não é lida em voz alta; ela muda o jeito de falar.
- Tags podem ser combinadas: `[serious] [slow]`.
- O v4 **não aceita** a pausa SSML `<break time="1s"/>`. Pausa se faz com reticências (...), ponto final e quebra de parágrafo. Para pausa longa, parágrafo novo começando com reticências.
- Ênfase: CAIXA ALTA numa palavra só, com moderação.
- Tag descritiva clara funciona melhor que tag vaga. Evitar tags que possam ser lidas como efeito sonoro quando a ideia é só o tom.

Referência oficial: https://elevenlabs.io/docs/best-practices/prompting/eleven-v4

## Tags do canal

| Uso | Tag |
|---|---|
| Narração de base (voz grave, documental) | `[serious]`, `[low voice]` |
| Gancho e ordens | `[serious] [slow]` |
| Mundo, rotina, cheiro, fome | `[calm]`, `[warm]` |
| Medo, noite, intimidade | `[whispers]`, `[quietly]` |
| Tensão subindo | `[tense]`, `[faster]` |
| Alguém não volta | `[sad]`, `[sighs]` + parágrafo com reticências |
| O outro lado (o inimigo é gente) | `[softly]`, `[slow]` |
| Fatos, números e nomes reais | `[matter-of-fact]` |
| Pergunta final | `[slow] [whispers]` |

Usar 1 tag a cada 2 a 4 frases, nas mudanças de tom. Tag demais deixa a voz instável.

## Formato de entrega
1. Um bloco de código por parte do episódio, na ordem: Gancho, Título, O mundo, Primeira prova, O outro lado, A escolha, O que aconteceu de verdade, A última imagem. Blocos menores ajudam a regerar só um trecho e já marcam os cortes da decupagem.
2. Dentro do bloco, **só** texto falado e tags. Nada de nome de cena, tempo, rubrica, asterisco ou markdown.
3. Números por extenso quando a leitura puder sair errada ("mil oitocentos e noventa e sete", "dezoito anos").
4. Nomes difíceis com a grafia que a voz lê certo (ex.: "Conselheiro", "Monte Castelo").
5. Fora dos blocos: total de palavras e duração estimada (cerca de 140 palavras por minuto).

## Exemplo (gancho)
```text
[serious] [slow] Bahia. Mil oitocentos e noventa e sete.

Você tem dezoito anos... e um fuzil que ainda não sabe usar direito.

... E uma ordem.

[low voice] Descer aquele morro. E não voltar enquanto Canudos estiver de pé.
```
