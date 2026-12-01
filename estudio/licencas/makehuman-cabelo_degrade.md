# Licença: cabelo `degrade`

| Arquivo | Bytes | Triângulos |
|---|---|---|
| `public/modelos/corpo/makehuman/cabelo_degrade_masculino.glb` | 208040 |  |
| `public/modelos/corpo/makehuman/cabelo_degrade_feminino.glb` | 203388 |  |

Validação: gltf-validator 0 erros (scripts/validar-assets.mjs).

## Licença

**CC0 1.0 Universal (domínio público)**: https://creativecommons.org/publicdomain/zero/1.0/

Sem atribuição obrigatória. Uso comercial, modificação e redistribuição permitidos.

## Origem

- Asset MakeHuman `hair/short02` do pack `makehuman_system_assets_cc0.zip` (https://files2.makehumancommunity.org/asset_packs/makehuman_system_assets/makehuman_system_assets_cc0.zip, página https://static.makehumancommunity.org/assets/assetpacks/makehuman_system_assets.html). Baixado em 2026-12-01, sha256 `b542127a8e25547c7c29c19f2d1d2adb9a664c80396ecd694095dbc8028a0107` (o mesmo pack das peças anteriores). Cabeçalho dos arquivos: "This asset was explicitly released as CC0 in september 2020."
- Citações literais da MakeHuman Community:
  - https://static.makehumancommunity.org/about/license.html: "All core assets are shared under Creative Commons, CC0. The effective consequence of this is that you are free to do as you see fit with the asset or derivates of the assets. You do not need to pay anything, include any copyright notices nor give attribution."
  - https://static.makehumancommunity.org/makehuman/faq/can_i_sell_models_created_with_makehuman.html: "The exported models end up being licensed CC0 (Creative Commons Zero)."
- Gerador: scripts/makehuman (Python + numpy/scipy/Pillow) do próprio projeto: ajuste .mhclo -> corpo pela malha base hm08 (base.obj CC0 do MakeHuman, só como referência geométrica, não distribuída), pesos e morphs interpolados do corpo; compressão @gltf-transform 4.1.1 + meshoptimizer 0.22 (MIT).

## Modificações

- Ajustado (fit .mhclo) aos corpos masculino e feminino e preso ao rig `game_engine`, com pesos e morphs (rosto/corpo) interpolados do corpo.
- Folga mínima de 3 mm do couro cabeludo e do corpo. Material com alpha (MASK 0,35), tingido pela paleta de cores de cabelo do estúdio.
- Degradê: volume some nas laterais e na nuca (offsets reduzidos por altura), mantido em cima.
- Textura WebP até 1024 px; EXT_meshopt_compression com quantização.

Ficha gerada em 2026-12-01 por `scripts/makehuman/gerar_fichas.py`.
