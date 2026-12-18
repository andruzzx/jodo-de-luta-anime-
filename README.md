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
