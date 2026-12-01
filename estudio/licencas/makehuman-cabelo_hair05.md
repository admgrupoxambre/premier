# Licença: cabelo `hair05`

| Arquivo | Bytes | Triângulos |
|---|---|---|
| `public/modelos/corpo/makehuman/cabelo_hair05_masculino.glb` | 177316 |  |
| `public/modelos/corpo/makehuman/cabelo_hair05_feminino.glb` | 165832 |  |

Validação: gltf-validator 0 erros (scripts/validar-assets.mjs).

## Licença

**CC0 1.0 Universal (domínio público)**: https://creativecommons.org/publicdomain/zero/1.0/

Sem atribuição obrigatória. Uso comercial, modificação e redistribuição permitidos.

## Origem

- Asset da MakeHuman Community (repositório de assets de usuários): "Hair 05" de **culturalibre** (nid 2445), página https://www.makehumancommunity.org/node/2445.
- Licença declarada no repositório: **CC0**; o cabeçalho do .mhclo/.mhmat do autor também declara CC0 (conferido pelo script; assets com cabeçalho AGPL foram descartados).
- Arquivos baixados de files.makehumancommunity.org em 2026-12-01: `hair_05.obj`, `hair_05.thumb`, `hair_05.mhmat`, `hair_05.mhclo`.
- Citações literais da MakeHuman Community:
  - https://static.makehumancommunity.org/about/license.html: "All core assets are shared under Creative Commons, CC0. The effective consequence of this is that you are free to do as you see fit with the asset or derivates of the assets. You do not need to pay anything, include any copyright notices nor give attribution."
  - https://static.makehumancommunity.org/makehuman/faq/can_i_sell_models_created_with_makehuman.html: "The exported models end up being licensed CC0 (Creative Commons Zero)."
- Gerador: scripts/makehuman (Python + numpy/scipy/Pillow) do próprio projeto: ajuste .mhclo -> corpo pela malha base hm08 (base.obj CC0 do MakeHuman, só como referência geométrica, não distribuída), pesos e morphs interpolados do corpo; compressão @gltf-transform 4.1.1 + meshoptimizer 0.22 (MIT).

## Modificações

- Ajustado (fit .mhclo) aos corpos masculino e feminino e preso ao rig `game_engine`, com pesos e morphs (rosto/corpo) interpolados do corpo.
- Folga mínima de 3 mm do couro cabeludo e do corpo. Material com alpha (MASK 0,35), tingido pela paleta de cores de cabelo do estúdio.
- Textura WebP até 1024 px; EXT_meshopt_compression com quantização.

Ficha gerada em 2026-12-01 por `scripts/makehuman/gerar_fichas.py`.
