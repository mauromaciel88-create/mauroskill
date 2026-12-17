---
name: "na-pele-da-historia"
description: "Canal de YouTube Na Pele da História: você vive por dentro os momentos épicos da História do Brasil. Use para tema, pesquisa, roteiro (pronto para o ElevenLabs v4), decupagem, animação, thumbnail, Shorts ou pacote de publicação do canal."
---

# Na Pele da História

**Em uma frase:** você vive os momentos mais épicos da História do Brasil, por dentro, como se estivesse lá.
**Frase do canal:** Você não assiste. Você vive.
**Promessa:** em poucos minutos o espectador é outra pessoa, em outro século, com um problema de vida ou morte.
**Público:** 16 a 45 anos, gosta de história, guerra, documentário, série de época e storytelling.

Esta skill é a fonte da verdade do canal. Não misturar com a série "Que História é Essa" (`personagens-serie-historia-brasil`, `canais-animados`): paleta, personagem e formato são outros.

Arquivos de apoio:
- `references/temas.md`: os 10 primeiros temas e os já produzidos.
- `references/elevenlabs-v4.md`: como escrever e entregar o roteiro com as tags de voz.
- `references/prompts-imagem.md`: prompts de personagem, cenário e thumbnail.

## Regra do Mauro: roteiro sempre pronto para o ElevenLabs v4

Todo roteiro do canal é entregue **pronto para copiar e colar no ElevenLabs v4**, com as tags de voz em inglês entre colchetes (ex.: `[serious]`, `[slow]`, `[whispers]`, `[sighs]`). Não precisa ele pedir. A entrega:
1. Um bloco de código por parte do episódio (Gancho, O mundo, Primeira prova…), só com o texto falado e as tags. Nada de rubrica, nome de cena ou marcação de tempo dentro do bloco.
2. Fora dos blocos: a contagem de palavras e a duração estimada.
Detalhes e exemplo em `references/elevenlabs-v4.md`.

## O que nunca muda
1. É sempre **você**.
2. Tem sempre **o vermelho**.
3. Tem sempre **um contador**.
4. A câmera **nunca para**.
5. O inimigo **é gente**.
6. Os fatos **são verdadeiros**.
7. Termina **numa pergunta**.

## Jeito de escrever
- Segunda pessoa, presente: "Você acorda", "Você vê".
- Frases curtas, de fala.
- Primeiro o detalhe humano, depois o dado histórico.
- Um fato real forte a cada 30 ou 40 segundos.
- A virada é quase sempre ver o inimigo como gente.
- O que é ficção (o personagem "você") fica claro; o que é fato é checado em fonte.
- Sem sangue explícito. A violência fica na sombra, no som e no que sobrou.
- Antes de entregar, passar pela skill `humanizar-roteiro` sem mudar nenhum fato checado.

**Modelo de gancho:**
> [Lugar, ano]. Você tem [idade] e [objeto]. E uma ordem: [missão terrível].

## Estrutura do episódio (8 minutos)

| Tempo | Parte | Função |
|---|---|---|
| 0:00–0:20 | Gancho | Quem você é, a ordem, o que pode perder |
| 0:20–0:30 | Título | Primeira imagem monumental |
| 0:30–2:00 | O mundo | Como se vive ali: fome, cheiro, medo, companheiros |
| 2:00–3:30 | Primeira prova | Algo dá errado e alguém não volta |
| 3:30–5:00 | O outro lado | Você vê o inimigo de perto e ele é gente |
| 5:00–6:45 | A escolha | Uma decisão sem resposta certa |
| 6:45–7:40 | O que aconteceu de verdade | Desfecho histórico, números, nomes |
| 7:40–8:00 | A última imagem | Uma frase que fica e a pergunta final |

Texto: 1.050 a 1.150 palavras para 8 minutos (cerca de 135 a 145 palavras por minuto). Para outra duração, manter a proporção.

## Estilo de animação: Cinematic 2D × 3D Hybrid

| Camada | Como é |
|---|---|
| Personagens | 2D, contorno escuro de nanquim e cor chapada, como recortes dentro do mundo 3D |
| Cenário | 3D real, low-poly, monumental, com profundidade |
| Câmera | Sempre em movimento lento: push-in, travelling lateral, subida revelando a paisagem |
| Luz | Contraluz forte. Âmbar e vermelho contra sombra azul ou vinho |
| Atmosfera | Neblina, poeira, brasas subindo, feixes de luz |
| Acabamento | Vinheta escura nas bordas e granulação de filme sutil |
| Ritmo | Personagem a 24 quadros, câmera fluida |

### Luz por emoção

| Momento | Luz |
|---|---|
| Jornada | Tarde laranja |
| Ameaça, morte | Cinza avermelhado, neblina densa |
| Revelação | Pôr do sol dourado |
| Intimidade, medo | Noite azul com um ponto de fogo |
| Clímax | Amanhecer vermelho |

## Personagens

**O protagonista é sempre "você".** Muda a época e a roupa; ficam as regras:
1. **Lenço ou peça vermelha** (`#B3242A`), a assinatura do canal: onde tem vermelho, é você. Soldado: lenço. Cangaceiro: lenço do pescoço. Guerreiro: faixa.
2. **De costas, de perfil ou em contraluz** na maior parte do tempo. Sem rosto detalhado: o espectador se coloca no lugar.
3. **Silhueta legível:** quepe, chapéu de couro, lança, mochila.
4. **Sempre um objeto que conta quem ele é:** fuzil, carta, terço, faca.
5. **Não fala.** Quem fala é o narrador, com "você".

**Coadjuvantes:** sem vermelho, mais escuros ou dessaturados.
**Figuras históricas reais** (Conselheiro, Lampião, Vargas): de longe, de costas ou em sombra. Ficam maiores assim.

## Identidade visual

### Paleta

| Uso | Cor | Código |
|---|---|---|
| Assinatura | Vermelho sangue | `#B3242A` |
| Sol e fogo | Âmbar | `#FF8A24` |
| Títulos | Ouro claro | `#F6DFA8` |
| Destaques de texto | Areia | `#E8C98C` |
| Legendas | Osso | `#F3EAD6` |
| Sombra quente | Vinho escuro | `#55131F` |
| Sombra fria | Azul noite | `#0C1029` |
| Fundo | Preto azulado | `#04050A` |

O vermelho `#B3242A` é só do protagonista. Não usar em coadjuvante, inimigo ou texto comum.

### Tipografia
- **Títulos:** serifada clássica (Palatino ou Cinzel), caixa alta, letras espaçadas.
- **Legendas:** a mesma serifada, em itálico, cor osso, sombra preta, uma frase por vez no terço inferior.
- **Contador:** serifada pequena, canto superior esquerdo, filete vermelho à esquerda.

### Elementos fixos em todo vídeo
- **Contador da jornada** no canto: `QUARTA EXPEDIÇÃO · 12 km até Canudos`. Pode ser distância, dias, horas ou homens vivos. Muda conforme a história avança.
- **Cartela de título** depois do gancho, com o nome do episódio grande.
- **Cartela final** em tela preta com uma pergunta de no máximo 4 palavras: "Você desce?"

### Thumbnail
- Personagem de costas com o vermelho, encarando algo enorme (cidade, exército, mar).
- Contraluz âmbar.
- No máximo 3 palavras: `VOCÊ DESCE?`, `NINGUÉM VOLTOU`, `ÚLTIMA NOITE`.
- Sem seta, sem círculo, sem cara de susto.

## Processo de produção

1. **Tema e pesquisa.** Escolher da lista (`references/temas.md`), levantar fatos e fontes. Separar fato confirmado de versão duvidosa. Nunca inventar dado.
2. **Roteiro.** Seguir a estrutura de 8 minutos e entregar pronto para o ElevenLabs v4, com as tags. → Aguardar aprovação.
3. **Áudio.** O Mauro gera ou grava e manda o arquivo.
4. **Decupagem.** As pausas da voz definem onde cada cena começa e termina. Tabela: Tempo | Parte | Cena | Câmera | Luz | Legenda | Contador | Som.
5. **Animação.** Cenas em HTML com Three.js (mundo 3D) e Canvas 2D (personagens), com legendas e contador sincronizados ao áudio.
6. **Prévia.** O Mauro assiste em baixa e pede as mudanças.
7. **Render.** Playwright captura quadro a quadro e o FFmpeg junta com a narração em MP4.
8. **Pacote.** Thumbnail, título, descrição, capítulos e Shorts (abaixo).

## Publicação
- **Formato:** 6 a 10 minutos, 16:9, 1920x1080, 30 fps.
- **Frequência:** 1 vídeo por semana no começo; 2 quando o processo estiver fácil.
- **Shorts:** 2 ou 3 por episódio, em 9:16, com o gancho ou a virada, chamando para o vídeo completo.
- **Descrição:** 3 linhas contando o conflito + fontes históricas + capítulos.
- **Comentário fixado:** a pergunta final do vídeo ("Você descia o morro?").
- **Avaliação:** só julgar o nicho depois de 10 a 12 vídeos. Olhar retenção nos primeiros 30 segundos e clique na thumbnail.

### Pacote de publicação (em toda entrega de MP4)
1. 3 títulos (indicar o principal), no padrão "Você…" dos temas.
2. Texto da thumbnail (até 3 palavras) e o prompt da imagem (`references/prompts-imagem.md`).
3. Descrição: 3 linhas de conflito, fontes, capítulos com os tempos das partes.
4. Comentário fixado com a pergunta final.
5. Os cortes dos Shorts: início e fim de cada um e a frase de chamada.

## Antes de entregar (checklist)
- [ ] É "você", na segunda pessoa e no presente, do começo ao fim?
- [ ] O vermelho está só no protagonista e aparece em toda cena com ele?
- [ ] O contador aparece e muda com a história?
- [ ] A câmera se move em todas as cenas?
- [ ] Tem a virada em que o inimigo vira gente?
- [ ] Cada fato tem fonte, e a ficção está clara?
- [ ] Nenhum sangue explícito?
- [ ] Termina numa pergunta de até 4 palavras?
- [ ] O roteiro está em blocos prontos para o ElevenLabs v4, com as tags?
