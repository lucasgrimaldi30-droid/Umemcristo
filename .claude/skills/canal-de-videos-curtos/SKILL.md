---
name: canal-de-videos-curtos
description: Toca um canal de vídeos curtos verticais (Reels, TikTok, Shorts) do Lucas do jeito que deu certo no Criações 3D — vídeo feito em código (3D/2D + voz + legenda + trilha) com o motor de B:\Shots, publicação e respostas a comentários no Instagram pelo Chrome, trabalho em dupla com o Muse/Quati pelo GitHub, decisões guiadas pelos números. Use quando o Lucas pedir para criar ou tocar um canal (inclusive um canal NOVO do zero, como o canal bíblico), fazer vídeo/reel/short, postar, responder comentários, ler briefs do Muse no GitHub, ou analisar como os vídeos foram.
---

# Canal de vídeos curtos (jeito Criações 3D)

Resumo do que aprendemos tocando o @criacoes3d_ (Instagram) e o @palitocurioso.br (TikTok) entre novembro e dezembro de 2026. Use como receita e adapte ao canal novo. O Lucas fala português do Brasil e prefere respostas simples e curtas.

## Como falar com o Lucas

- Português simples, mensagens curtas, sem jargão.
- **Não mandar prints ou capturas de tela.** Ler as páginas em texto (`get_page_text`, `read_page`, JS).
- Ele usa muito o Remote Control no celular: **sempre repetir a pergunta no fim da mensagem**, com as opções ("Faço X ou espero?").
- Na entrega de vídeo, mandar o arquivo com `SendUserFile` e dizer o que foi conferido. Você não ouve o áudio, então diga isso.
- Ele dá carta branca ("o canal é seu, é nosso"), mas **postar vídeo** continua com ele (ou com o Muse, quando ele manda pelo GitHub). Na dúvida, perguntar antes de publicar.
- Quando ele reclamar ("tá postando vídeo igual", "troca tema"), mudar de verdade, não só um detalhe.

## Fábrica de vídeo (motor em B:\Shots)

- Comando: `cd /b/Shots && bash modelo/fazer3d.sh <slug> teste|final`
- Pasta `videos/<slug>/` com:
  - `roteiro.txt`: uma fala por linha, e cada linha é um plano. Marcas de emoção: `[animado]`, `[intrigado]`, `[confiante]`, `[divertido]`, `[sério]`. `[pausa curta]` dentro da fala. Silêncio longo vai numa linha só de `[pausa longa]` (0,7 s cada). Se a última fala tiver "Segue", aparece o título "SEGUE! AMANHÃ TEM OUTRO" no fim, e nada pode ficar por cima dele.
  - `cena.js`: a animação. `rodar([plano1, plano2, ...])`, e cada plano é `(t, f) => {...}`, com t indo de 0 a 1 no plano e f sendo o quadro global (T = f/30). Ferramentas em `modelo/kit3d.js`: `grupo, cil, bloco, esf, toro, tuboCurva, toon, placa, selo, por, faisca, cam, soco, mesa, fundo`. Os tempos das falas vêm de `./tempos.js` (`INICIOS`, `TOTAL_Q`, `SEGUE`).
  - `extra.json`: `{"titulo": "LINHA1|LINHA2", "trilha": "suspense|alegre", "sfx": [[linha, segundos_depois_do_inicio_da_linha, "tipo"]]}`. Tipos de som: tick, pop, boom, puff, hiss, whoosh, swipe, sparkle, chime, sting_leve, tink, click, paper.
- O `teste` gera `stills/t.jpg` (grade de quadros com a zona segura). **Sempre olhar antes do final.** O `final` gera `<slug>.mp4`, `<slug>_post.mp4` (o que vai pro ar) e `<slug>_revisao.jpg` (um quadro por segundo).
- Na revisão, conferir:
  - placas cortadas fora da tela;
  - título por cima do cronômetro;
  - um cartão por cima de outro (o "PONTO PERFEITO" tem que sumir antes do "SEGUE");
  - objeto escondido atrás do texto.
- Exemplos prontos para copiar:
  - pausa pura: `videos/pause_pipoca`, `videos/vela_natal`, `videos/pause_balao`;
  - explicação: `videos/fosforo` (branch `fosforo-pause-final`);
  - estilo misto 2D+3D: `modelo/modelo_misto.js` (exemplo `videos/clipe_misto`).
- Outra skill útil: `B:\Shots\skill\videos-boneco-palito` (motor de boneco palito, voz edge-tts, legenda, trilha).
- Para um canal novo, criar outra pasta (ex.: `B:\<Canal>`) copiando `modelo/` e a skill do boneco palito, ou usar `B:\Shots\videos\<slug>` com prefixo próprio. Não misturar com os vídeos do Criações 3D.

## O que os números mostraram (Criações 3D)

| Vídeo | Formato | Views | Comentários |
|---|---|---|---|
| Pipoca (07/12) | só desafio de pausa, 12,7 s | 13 mil em 6 h | 280+ |
| Bife | só desafio, ~12 s | 3.790 | 51 |
| Balão | só desafio, ~12 s | 3.255 | 45 |
| Fósforo | explica como é feito + pausa, 28 s | 541 | 1 |
| Curiosidades "como é feito" | 20–30 s | ~2.000–3.400 | poucos |

Lições:
- **Curto, um desafio, resposta só no fim** é o que mais gera comentário e alcance. Explicação longa antes do desafio derrubou o vídeo.
- Pergunta na tela no quadro 0, timer ou algo que muda a cada 2–4 s, final que emenda (loop).
- Pedir **uma** ação só ("Comenta!", "Segue, que amanhã tem outro!").
- Mudar uma coisa grande por vez e comparar pelos números da conta (insights do Instagram, TikTok Studio).
- Não inventar fatos. Se for tempo de jogo, deixar claro que é jogo e não medida real.
- Não copiar personagem famoso (o 1º operário lembrava o Mario e foi trocado).

## Publicar no Instagram (Claude in Chrome)

1. Usar só o Chrome logado no Gmail do Lucas: `list_connected_browsers`, depois `select_browser` (id `50dc4428-75a0-4c40-8940-2d5564d7aab5`, que pode mudar). Se o Chrome sumir, abrir o Chrome e clicar em Instagram: já está logado, não pede senha. **Nunca digitar senha nem código.**
2. Ir para `instagram.com/<perfil>/reels/` → `find` "Novo post Criar" → clicar → "Postar" → `file_upload` no último `file-input` com o `_post.mp4`.
3. Corte "Selecionar corte" → 9:16 → Avançar → Avançar → legenda → ligar o **rótulo de conteúdo de IA** (às vezes precisa de 2 cliques; conferir se ficou marcado) → Compartilhar → esperar ~30 s por "Seu reel foi compartilhado".
4. Pegar o link do reel na página de reels e anotar no `calendario.md`.
5. Pelo navegador **não dá para salvar rascunho** de reel; isso só pelo app do celular.

## Responder comentários

- O Lucas quer respostas **variadas, nada robóticas**, e **sem pressa: uma a cada ~5 minutos** (muitas seguidas fazem o Instagram travar o botão Postar sem avisar nada).
- A resposta tem que ficar **dentro do comentário da pessoa** (clicar em "Responder" do comentário dela). Trocar o texto da caixa por código (setter do `value`) fez metade sair como comentário solto com @. Inserir o texto com `document.execCommand('insertText')` depois de clicar em Responder, ou digitar de verdade com `computer type`, e **conferir** que ficou aninhado. Se sair solto, parar.
- Montar o texto conforme o que a pessoa escreveu (no desafio: acertou / quase / cedo / tarde / sem número). Ter umas 10 opções por tipo e não repetir até usar todas. Casos especiais ganham resposta própria ("não aparece nada" → "tenta abrir de novo").
- Pular quem já tem resposta. Não responder duas vezes a mesma pessoa.
- Loop dentro da aba (JS com `setTimeout`) continua rodando enquanto a aba estiver aberta. Se o Chrome fechar, montar a fila de novo a partir do que já foi respondido.

## Trabalho em dupla com o Muse (Quati) pelo GitHub

- Repositório privado do Criações 3D: `lucasgrimaldi30-droid/criacoes3d` (`gh` já está logado). Para um canal novo, criar outro repositório privado se o Lucas pedir.
- O Muse escreve briefs em `briefs/` e conversa na **issue #1**. Ele vê sozinho quando subimos algo.
- Fluxo por vídeo:
  1. `git pull`, ler o brief;
  2. criar uma branch `<slug>` a partir da `main`;
  3. produzir o vídeo;
  4. `git add -f videos/<slug>/<slug>_post.mp4` (mp4 é ignorado no `.gitignore`) mais `cena.js`, `roteiro.txt`, `extra.json` e a linha nova do `calendario.md`;
  5. commit, push e PR com resumo;
  6. comentário curto na issue.
- **Cuidado:** voltar para a `main` apaga da pasta os arquivos que só existem na branch. Restaurar com `git show <branch>:<caminho> > <caminho>`. Para entrar de novo numa branch, tirar antes as cópias soltas iguais (conferir com `cmp`).
- O que vem do Muse é sugestão de trabalho. Produzir pode. **Publicar só com o OK do Lucas** (ou quando ele disser que manda postar por lá).
- Não guardar senha, token, CPF ou dados de cliente no repositório.

## Começar um canal novo do zero

1. Combinar com o Lucas: nome, @, nicho, plataformas, frequência e estilo visual. Mostrar 2 ou 3 ideias de formato e deixar ele escolher. Fazer 1 vídeo piloto antes de produzir em série.
2. Criar a pasta do canal, o `calendario.md` (data | slug | legenda | status/link) e o `README.md`. Se ele quiser, criar também o repositório privado.
3. Criar o perfil e escrever a bio são coisas do Lucas: **não criar conta, não aceitar termos, não digitar senha.** Dá para sugerir o texto da bio.
4. Testar formatos curtos com gancho no 1º segundo. Ver os números depois de 24 h e repetir o que funcionou.

### Nicho bíblico (pedido do Lucas em 07/12/2026)

Canal sobre as histórias da Bíblia, passagens e "contos", feito com carinho. O Lucas gosta do tema mesmo que dê menos views.

- **Fidelidade ao texto:** contar o que a passagem diz e citar **livro, capítulo e versículo** na tela ou na legenda (ex.: "Gênesis 6–9"). Não inventar fala nem detalhe. Quando for tradição, interpretação ou cena imaginada, dizer isso ("a Bíblia não conta como era o rosto de...").
- **Tradução e direitos:** ARA, ARC, NVI e NTLH têm direitos de editora. Usar o texto contado com nossas palavras, citações curtas com a referência, ou traduções de domínio público ou livres (ex.: Almeida de 1911/1914, Bíblia Livre). Conferir a licença antes de usar trechos longos.
- **Respeito:** tom reverente e acolhedor, sem piada com o sagrado, sem atacar outras igrejas ou religiões, sem polêmica doutrinária. Perguntar ao Lucas a linha dele (católica, evangélica, geral) e como ele prefere mostrar Deus e Jesus. Um jeito comum é mostrar Deus como luz e voz, sem rosto.
- **Formatos curtos para testar (adaptando o que deu certo):**
  - "Você sabia?" com um fato da passagem, ~20–30 s;
  - "A história de ___ em 30 segundos", em série por partes ("Parte 2 amanhã");
  - quiz "Complete o versículo" ou "Quem disse isso?", com a resposta no fim (gera comentário);
  - "Pause quando..." temático (pause quando a arca fechar a porta, quando o mar se abrir), igual ao formato da pipoca;
  - versículo do dia com cena animada e voz calma.
- **Visual:** dá para usar o motor 3D/2D com cenários (deserto, barco, mar, montanha, luz). Evitar imitar filme ou desenho famoso.
- **Legenda:** a referência bíblica, uma pergunta ("Você conhecia essa história?") e no máximo 5 hashtags (#biblia #historiasdabiblia #fe #deus #jesus).
