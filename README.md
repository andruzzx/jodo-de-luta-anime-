# Luta na Laje (protótipo)

Jogo de luta 2D cartoon (Godot 4) — protótipo jogável no navegador/celular.

Jogar: https://andruzzx.github.io/jodo-de-luta-anime-/

Controles: setas/A-D andar, W/seta pra cima pulo, J soco, K chute, L defesa, U especial (barra cheia); no celular, botões touch na tela (PULO e ESPECIAL incluídos).

Atualização (playtest): golpes acertam sem demora (soco dela 0,10s, chute dela 0,16s, soco dele 0,15s, chute dele 0,22s até o impacto), animações sincronizadas e mais fluidas, dano rebalanceado (ela 5/8, ele 8/12, vida 100, defesa deixa passar 10%).

Correção v4: o pck foi reexportado com o Godot 4.7.2, a mesma versão do motor publicado (index.js/index.wasm). A versão anterior misturava pck do Godot 4.3 com motor 4.7.2 e congelava na tela roxa. Não reexportar com outra versão sem trocar o motor junto.

Atualização v5: pulo (com golpe aéreo), barra de especial que enche ao acertar/levar dano e golpe especial dos dois (ela 3x6=18, ele 3x7=21 com aviso visual antes). Pck exportado com Godot 4.7.2, mesma versão do motor publicado.
