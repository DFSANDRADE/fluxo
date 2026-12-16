# Changelog

Todas as mudanças relevantes do Fluxo. Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e [Versionamento Semântico](https://semver.org/lang/pt-BR/).

## [0.2.8] — 2026-12-16

Tela "EM MANUTENÇÃO — Voltamos em instantes" em tudo.

### Corrigido
- **"Em manutenção" não era manutenção — era a conta lotada:** cada conta do provedor aceita **2 conexões ao mesmo tempo**, e o provedor revende uma conta de outro painel; quando o limite estoura, ele redireciona pra um vídeo `manutencao.mp4` **com cabeçalho de vídeo normal**. O Fluxo repassava esse vídeo como se fosse o filme. Agora o servidor reconhece o redirect pra manutenção e responde **"provedor lotado"** (503); o player mostra o aviso **"⏳ Provedor lotado agora (limite de conexões da conta) — liberando e tentando de novo…"** e tenta sozinho até liberar, tocando **direto** (sem cair à toa na conversão).
- **Download gravava o vídeo de manutenção como o filme:** um cache baixado na hora da lotação ficava "pronto" com o vídeo de 606 KB no lugar do filme (aconteceu com o Klaus). Agora nunca grava: cache temporário é cancelado, download permanente espera a conta liberar e continua do byte certo (a retomada confere que o pedaço é do mesmo arquivo e começa no byte esperado — nada de vídeo de manutenção colado no meio). Downloads de filme/episódio com menos de 2 MB (página de erro ou vídeo de manutenção) são apagados sozinhos.
- **Arquivo baixado que não toca (sumiu ou estava quebrado):** o player desiste dele e toca direto do provedor, em vez de cair na conversão.

### Alterado
- **Quem assiste tem prioridade sobre o cache:** só **1 cache temporário por vez** (abrir outro título cancela o do anterior); **sair do vídeo cancela** o cache que aquele aparelho tinha começado; e se o provedor estiver lotado na hora do play, os caches em 2º plano são cancelados pra liberar a conta. Antes, cada título testado deixava um filme de ~2 GB baixando em 2º plano, ocupando as 2 conexões da conta — e tudo que você abria depois mostrava "manutenção".

## [0.2.7] — 2026-12-16

O provedor renumerou o catálogo inteiro e nada mais tocava — "já baixou" com 0 MB.

### Corrigido
- **"Já baixou" com 0 MB e filme que não tocava:** o provedor (painel XUI.one) responde um ID que não existe mais com **HTTP 200 + uma página HTML** ("INVALID_STREAM_ID"). O Fluxo aceitava essa página como se fosse o filme: o download de ~1,6 KB era marcado como **pronto** e o player tentava tocar a página. Agora o servidor reconhece página no lugar de vídeo, responde **404 claro**, o download vira **erro** (nada é gravado) e a conversão recusa o link. Os downloads falsos que já existiam são **apagados sozinhos** (no boot e de hora em hora).
- **Provedor renumerou o catálogo (todos os IDs mudaram):** histórico, favoritos, "continuar assistindo", "mais vistos" e páginas abertas ficaram apontando pra IDs mortos. Agora:
  - ao tocar um ID que não existe mais, o player **procura o mesmo título pelo nome** no catálogo novo (ignorando pontuação e o "(ano)" que o provedor também tirou de vários nomes, e mantendo a versão: [L], 4K, ano do remake), **corrige as referências salvas** e toca — retomando do ponto. Episódio é achado pelo número; se o "continuar" antigo não tinha o número, abre a série no catálogo novo pra escolher;
  - depois de cada atualização do catálogo, o **servidor corrige sozinho** os IDs mortos salvos de **todos os perfis** (com backup do estado antes da primeira correção). Linhas de histórico por episódio são preservadas: só o ID da série é atualizado;
  - quando aparece um ID morto, o servidor **reconstrói o índice** na hora (no máx. 1x a cada 10 min) em vez de esperar as 6 h normais;
  - título que saiu do catálogo de verdade mostra aviso claro, sem loop.
- O "continuar assistindo" de série agora guarda o **número do episódio e a temporada**, pra achar o episódio exato numa próxima renumeração.

## [0.2.6] — 2026-11-28

Episódios que cortavam no meio, pulavam pro próximo ou voltavam pro começo. Tudo com a mesma raiz: o provedor **derruba a conexão no meio do arquivo** (com frequência, em alguns títulos) e o Fluxo reagia errado a isso.

### Corrigido
- **Episódio "acabava" no meio e pulava pro próximo:** quando o provedor cortava a conexão, o servidor fechava a resposta como se o arquivo tivesse terminado; o navegador entendia "fim do vídeo" e o player avançava pro próximo episódio — que começava "em outra cena", porque o anterior não tinha acabado. Agora:
  - o **servidor retoma sozinho do byte exato onde o provedor cortou** e continua na mesma resposta (o player nem percebe). Se não der pra retomar, responde com **erro** — nunca com um fim falso;
  - o **player só avança de episódio se chegou mesmo no fim** (até 5 s da duração real). Um "fim" antes disso é tratado como queda: reconecta no mesmo ponto. Se o arquivo estiver realmente cortado no provedor naquele ponto, depois de 3 tentativas mostra um aviso claro em vez de ficar em loop. Vale também pra filmes.
- **Voltava pro começo depois de muitas travadas:** ao reconectar, o vídeo recomeça do zero *enquanto* volta pro ponto certo; esse "zero" temporário sobrescrevia a posição guardada. Agora a posição só é atualizada depois que o vídeo voltou de fato ao ponto.
- **Reconectar com o episódio já baixado dava erro:** a reconexão apontava pra uma rota que não existe (`/dl/…`), o que dava 404 e jogava o vídeo à toa no modo "conversão" (por isso aparecia "transcode H265→H264" em episódio comum). Agora reconecta no arquivo baixado.
- **Download cortado era marcado como pronto:** se o provedor derrubasse a conexão no meio do download, o arquivo ficava pela metade e era marcado como concluído. Agora o download **retoma do byte onde parou** e só é marcado como pronto se vier **completo** (testado com 65 cortes num episódio de 206 MB: arquivo idêntico ao original).

### Alterado
- **Assistir = baixar, de verdade:** o cache temporário começa a baixar em **5 s** (era 30 s) e, quando termina (o servidor baixa o episódio inteiro em segundos), o **player troca sozinho pro arquivo do servidor no mesmo ponto**, com aviso na tela. A partir daí não depende mais do provedor — acabam os cortes e as travadas daquele episódio. Antes o arquivo ficava pronto no servidor mas o player continuava puxando do provedor até o fim.

## [0.2.5] — 2026-11-26

Organizar e limpar os Baixados sem precisar de rede/Samba.

### Adicionado
- **Organizar os Baixados:** a aba agora é uma **grade** (não mais uma fileira rolável) com ordenação por **Recentes**, **A-Z** ou **Pasta** (agrupa por pasta, ótimo pra achar episódios de uma série/torrent). A ordem escolhida fica salva.
- **Excluir arquivo direto pela tela:** cada item dos Baixados ganhou uma **🗑 lixeira** (aparece ao passar o mouse / sempre visível no toque). Apaga o arquivo do servidor na hora — não precisa mais entrar no Samba pra deletar. Pede confirmação, porque é definitivo.
- **Limpar temporários:** botão **🧹** que apaga de uma vez os caches de "assistir" (os TEMP de 24h) e as versões preparadas de áudio (que são refeitas quando precisar). O que você baixou de propósito **não é tocado**.

### Corrigido
- As versões preparadas de áudio (pasta interna `_prep`) não aparecem mais misturadas na lista de Baixados.

## [0.2.4] — 2026-11-26

Som nos arquivos de torrent que vinham mudos.

### Corrigido
- **Áudio mudo em MKV de torrent (EAC3/AC3/DTS):** muito arquivo de série/filme baixado por torrent vem em MKV com áudio **EAC3 (Dolby Digital+)**, **AC3** ou **DTS** — o navegador toca o vídeo normal mas o **áudio fica mudo, sem dar erro nenhum** (o vídeo é h264, que toca; só o áudio é que ele não sabe decodificar). Agora o Fluxo detecta isso no servidor (via ffprobe) e resolve dos **dois jeitos**: toca **na hora** por uma conversão ao vivo do áudio (som imediato) e, em paralelo, **prepara uma versão definitiva** — copiando o vídeo sem recomprimir e convertendo só o áudio pra AAC — que mantém a **barra de tempo cheia** e o seek. Quando fica pronta (uns segundos), avisa pra tocar de novo já com barra + áudio. As versões preparadas são apagadas sozinhas depois de 14 dias sem uso, pra não lotar o disco.

## [0.2.3] — 2026-11-26

Controle e clareza nos downloads de torrent.

### Adicionado
- **Pausar / Retomar torrent:** cada download ganhou um botão **⏸ / ▶**. Um torrent que entrou **pausado** (ou que você pausou) agora religa com um clique, sem precisar mexer no transmission na mão.
- **Confirmação ao cancelar:** cancelar um download em andamento agora pede confirmação (apaga o que já baixou), pra não perder progresso por engano.

### Corrigido
- **Status honesto do download:** o `0% · parado · 0.0 MB/s` enganava — parecia travado quando era só o torrent **pausado** ou ainda **procurando peers**. Agora cada estado tem nome e cor próprios: **⏸ pausado**, **🔍 procurando peers…**, **🧲 lendo o magnet…**, **🔎 checando arquivos…**, **⬇ baixando** e **concluído ✓**. Enquanto procura peers/lê o magnet, a barra "respira" pra deixar claro que está trabalhando, não parado. A velocidade só aparece quando realmente há download.

## [0.2.2] — 2026-11-25

Gerenciar o histórico e reproduzir melhor o conteúdo convertido.

### Adicionado
- **Excluir do histórico:** cada item ganhou um 🗑. Item só **assistido** some na hora (é um registro local); item **baixado** confirma antes, porque remover de vez também apaga o arquivo baixado (e avisa que não dá pra desfazer).
- **Limpar histórico:** botão **🧹 Limpar** zera de uma vez os assistidos e o "continuar assistindo". Os arquivos baixados **continuam** — para apagar um, use o 🗑 dele.

### Corrigido
- **Conteúdo convertido retoma de onde parou:** vídeo que o servidor converte na hora (HEVC/4K do provedor ou arquivo local em codec antigo) recomeçava do zero ao reconectar depois de um travamento. Agora o servidor reabre a conversão no ponto exato (o player passa a posição com `?t=`) tanto na reconexão quanto ao trocar para o modo de conversão.
- **Menos pixelização** (quadradinhos de cor) no conteúdo convertido: keyframe a cada ~1 s (recupera de um engasgo em cerca de metade do tempo) e descarte de pacote corrompido em vez de mostrar bloco quebrado. O ajuste de baixa latência passou a valer só para canais ao vivo — no VOD a imagem fica mais estável.
- **Diagnóstico mais honesto:** quando provedor e servidor estão no ar, o "Travou ou tá ruim?" não culpa mais a sua rede/Tailscale por padrão — diz que está tudo normal e que o engasgo foi passageiro.

## [0.2.1] — 2026-11-17

Correção pontual de reprodução.

### Corrigido
- **Voltar de onde parou após cair de rede:** quando um filme ou episódio caía por queda de rede (não só travamento), o player reconectava e **voltava para o começo, se comportando como se fosse ao vivo**. Causa: numa queda de rede o navegador zera a posição do vídeo, e a posição de retomada só era guardada no início da reprodução. Agora a posição é atualizada continuamente e o player sempre reconecta no ponto exato em que estava.

## [0.2.0] — 2026-11-09

Release focada em **resiliência** (não cair, não sumir conteúdo) e em **tocar o que antes não tocava**.

### Adicionado
- **Navegação de episódios no player:** botões ⏮ Anterior / Próximo ⏭ agrupados na caixa de "próximo episódio", que some sozinha em tela cheia. Funcionam inclusive ao retomar um episódio pelo **Histórico** ou **Continuar assistindo** (o app guarda um mapa episódio→série e rebusca a temporada no provedor).
- **Cache do catálogo em disco:** o catálogo sobrevive a reinício do serviço **e** a quedas do provedor. Um auto-recuperador tenta sozinho a cada 5 min e preenche assim que o provedor volta — sem precisar reiniciar nada.
- **Conversão automática de arquivos locais com codec antigo:** torrents e DvdRips em DivX/Xvid (MPEG-4 Part 2) que só davam áudio com tela preta agora tocam — o servidor converte pra H.264 na hora, com aviso claro na tela.
- **Status real do provedor no diagnóstico:** o painel "Travou ou tá ruim?" mostra se o provedor está **no ar** ou **FORA (HTTP xxx)**.

### Corrigido
- **Catálogo não some mais** quando o provedor pisca ou devolve erro (502/503): o último catálogo bom é mantido em vez de ser sobrescrito por vazio.
- **Servidor não cai mais** quando o cliente fecha o vídeo no meio da reprodução (`ERR_STREAM_WRITE_AFTER_END`): fim do loop de reinícios que obrigava a clicar no botão de manutenção.
- **Reconexão automática mais rápida** no travamento (~6s, era 12s), com mensagem clara de que está se recuperando sozinho.
- **Diagnóstico honesto:** parou de culpar a rede do usuário quando o problema é o provedor (antes só media latência; um 502 responde rápido e enganava o diagnóstico).

## [0.1.0]

- Versão inicial publicada: player IPTV web (ao vivo, filmes, séries), busca unificada, EPG/guia, perfis com perfil **Kids** (filtro de conteúdo, sem aba Torrents, PIN), tela de administração de provedores, downloads offline + cache temporário, integração com torrents (Jackett) e transcode de HEVC/4K → H.264.
