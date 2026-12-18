# Luta na Laje (protótipo)

Jogo de luta 2D cartoon (Godot 4) — protótipo jogável no navegador/celular.

Jogar: https://andruzzx.github.io/jodo-de-luta-anime-/

Controles: setas/A-D andar, W/seta pra cima pulo, J soco, K chute, L defesa, U especial (barra cheia); no celular, botões touch na tela (PULO e ESPECIAL incluídos).

Atualização (playtest): golpes acertam sem demora (soco dela 0,10s, chute dela 0,16s, soco dele 0,15s, chute dele 0,22s até o impacto), animações sincronizadas e mais fluidas, dano rebalanceado (ela 5/8, ele 8/12, vida 100, defesa deixa passar 10%).

Correção v4: o pck foi reexportado com o Godot 4.7.2, a mesma versão do motor publicado (index.js/index.wasm). A versão anterior misturava pck do Godot 4.3 com motor 4.7.2 e congelava na tela roxa. Não reexportar com outra versão sem trocar o motor junto.

Atualização v5: pulo (com golpe aéreo), barra de especial que enche ao acertar/levar dano e golpe especial dos dois (ela 3x6=18, ele 3x7=21 com aviso visual antes). Pck exportado com Godot 4.7.2, mesma versão do motor publicado.

Atualização v6: sons de golpe e música de fontes externas gratuitas com licença clara. Efeitos dos packs de áudio da Kenney (Impact Sounds, RPG Audio, Digital Audio, Sci-Fi Sounds, Interface Sounds), licença CC0. Música de fundo "Heavy battle music" de Davieplier via OpenGameArt.org, licença CC0 (crédito registrado a pedido do autor). Botão SOM: ON/OFF na HUD; a música começa após a primeira interação. Pck exportado com Godot 4.7.2, mesma versão do motor publicado.

Atualização v7: tela de seleção de personagens — Akira Faísca (rápida, "Piscou, apanhou.") vs Dante Brutal (forte, "Corre que eu tô vindo."). O jogador pode controlar qualquer um dos dois (toque ou setas + Enter, botão LUTAR!); a CPU assume o outro com IA adaptada ao estilo. Nomes na HUD, tela VS, K.O. com nome do vencedor, revanche mantendo a escolha e botão SELEÇÃO para trocar. Pck exportado com Godot 4.7.2, mesma versão do motor publicado.

Atualização v8: terceiro lutador no elenco — Jonas, capoeirista equilibrado de alcance longo ("Entra na roda se tu aguenta."). Palma dano 6 (impacto 0,12s, alcance 252px), chute alto dano 10 (impacto 0,20s, alcance 295px, o maior do elenco), especial giro de capoeira com 3 impactos somando 19 após aviso curto de 0,30s. Tela de seleção com três lutadores; a CPU assume um dos outros dois, com IA do Jonas mantendo distância e chutando de longe. Pck exportado com Godot 4.7.2, mesma versão do motor publicado.

Atualização v9: segundo cenário Feira Noturna (feira brasileira à noite, barracas de açaí/pastel, luzinhas, rua de pedra molhada) ao lado da Laje ao Pôr do Sol, com escolha de cenário (miniaturas, toque ou setas + Enter, opção aleatória) depois de escolher o lutador. Partidas em rounds melhor de 3: vence quem ganhar 2 rounds, bolinhas de rounds na HUD, anúncio ROUND 1/2/3 e LUTEM!, vida/posições/timer (60s) resetam a cada round e a barra de especial mantém metade entre rounds. Tempo esgotado decide pelo HP; empate exato dá um round pra cada um (se os dois chegarem a 2 no empate, placar volta a 1x1 e o próximo é o decisivo). Fim da partida com placar e botões REVANCHE (mesmos lutadores/cenário), CENÁRIO e SELEÇÃO. Pck exportado com Godot 4.7.2, mesma versão do motor publicado, em 4 partes base64 de até 2,7M caracteres.

Atualização v10: fluidez das animações dos três lutadores, a partir de referências externas gratuitas de animação de luta (Yellow Man/itch.io e Angel Fighters Lite só como referência de timing/poses; Boxer Game Character do OpenGameArt, CC0, baixado e medido como referência; nenhum personagem foi trocado). Folhas novas de poses intermediárias dos personagens aprovados (antecipação agachada, recuperação de soco/chute, câmara de joelho, pulo subindo/caindo, pouso, pose de especial; Jonas com ginga dos dois lados, ginga baixa, giro e bananeira), golpes com 5–7 poses e durações calibradas para o impacto cair nos mesmos tempos de sempre, squash and stretch procedural, arcos de movimento na cor de cada lutador e faísca de impacto externa animada em 7 frames ("Hit Animation", de Sinestesia, OpenGameArt, licença CC0). Combate/danos/tempos inalterados. Pck exportado com Godot 4.7.2, mesma versão do motor publicado, em 4 partes base64 de até 2,7M caracteres.
