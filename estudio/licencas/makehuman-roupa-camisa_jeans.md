# Licença: roupa `camisa_jeans`

**Camisa jeans.** Categoria: superior.

| Arquivo | Bytes | Triângulos |
|---|---|---|
| `public/modelos/roupas/makehuman/camisa_jeans_masculino.glb` | 306932 | 8012 |
| `public/modelos/roupas/makehuman/camisa_jeans_feminino.glb` | 310316 | 8012 |

Validação: gltf-validator 0 erros (scripts/validar-assets.mjs).

## Licença

**CC0 1.0 Universal (domínio público)**: https://creativecommons.org/publicdomain/zero/1.0/

Sem atribuição obrigatória. Uso comercial, modificação e redistribuição permitidos.

## Origem

- Asset MakeHuman `clothes/male_casualsuit01` do pack `makehuman_system_assets_cc0.zip` (https://files2.makehumancommunity.org/asset_packs/makehuman_system_assets/makehuman_system_assets_cc0.zip, página https://static.makehumancommunity.org/assets/assetpacks/makehuman_system_assets.html). Baixado em 2026-12-01, sha256 `b542127a8e25547c7c29c19f2d1d2adb9a664c80396ecd694095dbc8028a0107` (o mesmo pack das peças anteriores). Cabeçalho dos arquivos: "This asset was explicitly released as CC0 in september 2020."
- Citações literais da MakeHuman Community:
  - https://static.makehumancommunity.org/about/license.html: "All core assets are shared under Creative Commons, CC0. The effective consequence of this is that you are free to do as you see fit with the asset or derivates of the assets. You do not need to pay anything, include any copyright notices nor give attribution."
  - https://static.makehumancommunity.org/makehuman/faq/can_i_sell_models_created_with_makehuman.html: "The exported models end up being licensed CC0 (Creative Commons Zero)."
- Gerador: scripts/makehuman (Python + numpy/scipy/Pillow) do próprio projeto: ajuste .mhclo -> corpo pela malha base hm08 (base.obj CC0 do MakeHuman, só como referência geométrica, não distribuída), pesos e morphs interpolados do corpo; compressão @gltf-transform 4.1.1 + meshoptimizer 0.22 (MIT).

## Modificações

- Ajustada aos corpos masculino e feminino do estúdio e presa ao rig `game_engine` de 53 ossos, com pesos de pele e morph targets do corpo interpolados.
- Folga mínima de 4 mm entre peça e pele (vértices empurrados para fora pela normal da pele).
- Máscara de pele por triângulo para os 4 corpos (M/F x LOD0/LOD1): `delete_verts` do .mhclo + toda pele que fica sob o tecido (até 5 cm) ou que atravessa a peça (`roupas.json`).
- Textura original do autor (sem logotipos), com variações de tinta por multiplicação.
- Peças densas simplificadas (meshoptimizer) para ~8k triângulos; texturas WebP até 1024 px; geometria quantizada e EXT_meshopt_compression.
- Peito sem relevo anatômico (`scripts/makehuman/busto.py`): o bico copiado do corpo foi removido (calota lisa ajustada em volta) e o tecido atravessa o vão entre os seios e a dobra de baixo; conferido por `testes/avatares/nunca_sem_roupa.cjs` (curvatura/relevo perto do mamilo).
- Marca/trade dress: sem logotipo nem desenho reconhecível de marca.

Ficha gerada em 2026-12-01 por `scripts/makehuman/gerar_fichas.py`.
