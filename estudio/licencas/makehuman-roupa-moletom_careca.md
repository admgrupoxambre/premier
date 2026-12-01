# Licença: roupa `moletom_careca`

**Moletom gola careca.** Categoria: superior.

| Arquivo | Bytes | Triângulos |
|---|---|---|
| `public/modelos/roupas/makehuman/moletom_careca_masculino.glb` | 288152 | 4541 |
| `public/modelos/roupas/makehuman/moletom_careca_feminino.glb` | 291640 | 4693 |

Validação: gltf-validator 0 erros (scripts/validar-assets.mjs).

## Licença

**CC0 1.0 Universal (domínio público)**: https://creativecommons.org/publicdomain/zero/1.0/

Sem atribuição obrigatória. Uso comercial, modificação e redistribuição permitidos.

## Origem

- Peça **gerada em código pelo próprio projeto** (`scripts/makehuman/gerar_moletom.py`): casca feita dos triângulos do corpo MakeHuman (CC0) do estúdio, afastada da pele e suavizada, com barra, gola e punhos cortados por superfícies lisas, com capuz, cordões, canelados e bolso desenhados em código. Nenhum asset de terceiros além do corpo CC0.
- Peito: a casca parte de uma base lisa (sem mamilo, busto arredondado, vão e dobra de baixo atravessados; `busto.py liso_peito`) e, no feminino, fica mais folgada.
- Citações literais da MakeHuman Community:
  - https://static.makehumancommunity.org/about/license.html: "All core assets are shared under Creative Commons, CC0. The effective consequence of this is that you are free to do as you see fit with the asset or derivates of the assets. You do not need to pay anything, include any copyright notices nor give attribution."
  - https://static.makehumancommunity.org/makehuman/faq/can_i_sell_models_created_with_makehuman.html: "The exported models end up being licensed CC0 (Creative Commons Zero)."

## Modificações

- Ajustada aos corpos masculino e feminino do estúdio e presa ao rig `game_engine` de 53 ossos, com pesos de pele e morph targets do corpo interpolados.
- Folga mínima de 4 mm entre peça e pele (vértices empurrados para fora pela normal da pele).
- Máscara de pele por triângulo para os 4 corpos (M/F x LOD0/LOD1): `delete_verts` do .mhclo + toda pele que fica sob o tecido (até 5 cm) ou que atravessa a peça (`roupas.json`).
- Textura "lisa": cor e estampas removidas (vestidos e saias: tecido liso gerado, sem a textura de origem) (só o sombreado do tecido), para tingir por cor no estúdio; sem logotipos.
- Peças densas simplificadas (meshoptimizer) para ~8k triângulos; texturas WebP até 1024 px; geometria quantizada e EXT_meshopt_compression.
- Marca/trade dress: sem logotipo nem desenho reconhecível de marca.

Ficha gerada em 2026-12-01 por `scripts/makehuman/gerar_fichas.py`.
