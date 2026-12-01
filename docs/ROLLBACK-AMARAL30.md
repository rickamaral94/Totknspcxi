# amaral.30 — rollback para o código da amaral.24

Pedido do Rick (29/11/2026), depois da amaral.29: "O jogo não aparece os textos, erro de shaders, vamos dar rollback
para onde estávamos antes desses erros acontecerem".

## O que é

- O código (runtime, gerador, Android, third_party) é o da **amaral.24** (`2ee651b`), a última versão testada sem erros
  gráficos no Odin 2 Portal.
- Ficam de depois: os docs (incluindo as notas da .25 à .29), o workflow de release (`.github/workflows/release.yml`), o
  `CLAUDE.md`, a cópia verificada do `dxbc` em `third_party/vendor` e o `tools/test_android_log_policy.py` da .29 (o da
  .24 já estava desatualizado em relação ao próprio código).
- versionCode 33 (para instalar por cima da .29, versionCode 32), `0.4.1-amaral.30`: número novo, acima do 0.4.0 da .25 à
  .29, e release normal, não pré-release (Rick, 29/11). Mesma assinatura
  (certificado `0969fc07…79bf`).
- O histórico não foi reescrito: a .25 à .29 continuam no branch, antes deste commit.

## O que sai junto (da .25 à .29)

- O merge com o TOTKDroid oficial 0.4.0 (builds urgentes de shader, vertex input dinâmico, `.smeta`, watchdog,
  "Ilimitado", sombras desligáveis, aspecto esticado, Variáveis do driver na tela de início etc.).
- As opções gráficas por assinatura na 1.4.2, o ThinLTO e a linha de CPU por draw (.27).
- As correções da .28 e da .29, que só existiam por causa do merge.

## Os defeitos de .25 a .29 (para quando o merge for refeito)

1. Imagem lavada de branco: `cbwin_bind` do upstream sem o nosso `cbwin_now` (.28 corrigiu).
2. Manchas brancas nos objetos: o set memo do upstream (51e5275) com o heap na GPU da 740 (.29 desligou).
3. Textos que não aparecem, "erro de shaders" (relato da .29, sem log ainda). Suspeito: a mudança dos textos do
   upstream (dd6c65f, "font glyph cache sampled, not hashed") ou o teste da janela nos shaders que a .28 religou.

Antes de um novo merge: trazer item por item, com teste no Odin de cada um, pela regra do `CLAUDE.md`.

## Atualização

- Instala por cima da .29.
- O código do jogo 1.4.2 é **recompilado no aparelho** na primeira abertura (o gerador volta ao da .24). Demora.
- Os shaders são traduzidos de novo na primeira vez.
- As Variáveis do driver da tela de início não existem na .24: o que estiver lá é ignorado.
- Opções que só existiam da .25 em diante somem do menu; o resto das configurações continua.

## Validação

- Host: `test_translate_ops.sh` 31/0 (o conjunto da .24), `test_native_timing_fixes.py`, `test_romfs_build.py`,
  `test_android_log_policy.py`, `test_native_fg_policy.py`, `test_fg_pacing.c`.
- `assembleRelease` assinado, certificado conferido, versionCode 33; `libmain.so` sem nenhuma string da .25 em diante.
- Aparelho: **confirmado** pelo Rick em 01/12/2026 ("Agora sim": textos e gráficos certos). Log de 16:00 (release
  `v0.4.1-amaral.30`, APK `71558d51…`): Turnip v5.9.19.1 (`40921809…`), LRZ ligado, 1x, SMAA, geração de quadros 2x com a
  máscara do HUD; 30,00 quadros reais/s e tela a 60 (p99 16,75 ms), GPU 19,22 ms por quadro real, SoC 47-53 °C; nenhum
  travamento, perda de dispositivo ou falha de tradução no log.
