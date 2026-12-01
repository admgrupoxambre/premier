# Licença: roupa `calca_jogger`

**Calça jogger.** Categoria: inferior.

| Arquivo | Bytes | Triângulos |
|---|---|---|
| `public/modelos/roupas/makehuman/calca_jogger_masculino.glb` | 219824 | 3448 |
| `public/modelos/roupas/makehuman/calca_jogger_feminino.glb` | 218016 | 3448 |

Validação: gltf-validator 0 erros (scripts/validar-assets.mjs).

## Licença

**CC0 1.0 Universal (domínio público)**: https://creativecommons.org/publicdomain/zero/1.0/

Sem atribuição obrigatória. Uso comercial, modificação e redistribuição permitidos.

## Origem

- Asset da MakeHuman Community (repositório de assets de usuários): "Jogging_Pants_2" de **joachip** (nid 3116), página https://www.makehumancommunity.org/node/3116.
- Licença declarada no repositório: **CC0**; o cabeçalho do .mhclo/.mhmat do autor também declara CC0 (conferido pelo script; assets com cabeçalho AGPL foram descartados).
- Arquivos baixados de files.makehumancommunity.org em 2026-12-01: `Jogging_Pants_2.obj`, `Jogging_Pants_2.thumb`, `Jogging_Pants_2.mhmat`, `Jogging_Pants_2.mhclo`.
- Citações literais da MakeHuman Community:
  - https://static.makehumancommunity.org/about/license.html: "All core assets are shared under Creative Commons, CC0. The effective consequence of this is that you are free to do as you see fit with the asset or derivates of the assets. You do not need to pay anything, include any copyright notices nor give attribution."
  - https://static.makehumancommunity.org/makehuman/faq/can_i_sell_models_created_with_makehuman.html: "The exported models end up being licensed CC0 (Creative Commons Zero)."
- Gerador: scripts/makehuman (Python + numpy/scipy/Pillow) do próprio projeto: ajuste .mhclo -> corpo pela malha base hm08 (base.obj CC0 do MakeHuman, só como referência geométrica, não distribuída), pesos e morphs interpolados do corpo; compressão @gltf-transform 4.1.1 + meshoptimizer 0.22 (MIT).

## Modificações

- Ajustada aos corpos masculino e feminino do estúdio e presa ao rig `game_engine` de 53 ossos, com pesos de pele e morph targets do corpo interpolados.
- Folga mínima de 4 mm entre peça e pele (vértices empurrados para fora pela normal da pele).
- Máscara de pele por triângulo para os 4 corpos (M/F x LOD0/LOD1): `delete_verts` do .mhclo + toda pele que fica sob o tecido (até 5 cm) ou que atravessa a peça (`roupas.json`).
- Textura "lisa": cor e estampas removidas (vestidos e saias: tecido liso gerado, sem a textura de origem) (só o sombreado do tecido), para tingir por cor no estúdio; sem logotipos.
- Peças densas simplificadas (meshoptimizer) para ~8k triângulos; texturas WebP até 1024 px; geometria quantizada e EXT_meshopt_compression.
- Marca/trade dress: sem logotipo nem desenho reconhecível de marca.

Ficha gerada em 2026-12-01 por `scripts/makehuman/gerar_fichas.py`.
