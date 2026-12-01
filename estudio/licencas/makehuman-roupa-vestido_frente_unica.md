# Licença: roupa `vestido_frente_unica`

**Vestido frente única.** Categoria: vestido.

| Arquivo | Bytes | Triângulos |
|---|---|---|
| `public/modelos/roupas/makehuman/vestido_frente_unica_masculino.glb` | 137648 | 3936 |
| `public/modelos/roupas/makehuman/vestido_frente_unica_feminino.glb` | 142616 | 3936 |

Validação: gltf-validator 0 erros (scripts/validar-assets.mjs).

## Licença

**CC0 1.0 Universal (domínio público)**: https://creativecommons.org/publicdomain/zero/1.0/

Sem atribuição obrigatória. Uso comercial, modificação e redistribuição permitidos.

## Origem

- Asset da MakeHuman Community (repositório de assets de usuários): "Knee-length Halter Dress" de **MargaretToigo** (nid 1853), página https://www.makehumancommunity.org/node/1853.
- Licença declarada no repositório: **CC0**; o cabeçalho do .mhclo/.mhmat do autor também declara CC0 (conferido pelo script; assets com cabeçalho AGPL foram descartados).
- Arquivos baixados de files.makehumancommunity.org em 2026-12-01: `dress_knee_halter.obj`, `Dress_Knee_Halter.thumb`, `dress_knee_halter.mhmat`, `dress_knee_halter.mhclo`.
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
- Peito sem relevo anatômico (`scripts/makehuman/busto.py`): o bico copiado do corpo foi removido (calota lisa ajustada em volta) e o tecido atravessa o vão entre os seios e a dobra de baixo; conferido por `testes/avatares/nunca_sem_roupa.cjs` (curvatura/relevo perto do mamilo).
- Marca/trade dress: sem logotipo nem desenho reconhecível de marca.

Ficha gerada em 2026-12-01 por `scripts/makehuman/gerar_fichas.py`.
