# amaral.29 — correção: manchas brancas nos objetos (reaproveitamento de descriptor sets)

Base: amaral.28 (`3421820`). versionCode 32, `0.4.0-beta-amaral.29`, mesma assinatura (certificado `0969fc07…79bf`).

## O defeito que sobrou na .28

A .28 tirou a imagem lavada de branco (constant buffers lidos no lugar com o sync lag), mas alguns objetos ainda saíam
como manchas brancas, com o bloom em volta: madeira, pedras e estruturas nas cavernas das Profundezas (Rick, 28 e 29/11,
Odin 2 Portal, Turnip v5.9.19.1, TOTK 1.4.2).

## O teste (Variáveis do driver, sem build)

| Variável (sozinha) | Imagem | CPU por draw da thread de render |
|---|---|---|
| `LARECOMP_CB_WINDOW=0` | manchas | 5,96 µs |
| `LARECOMP_SET_MEMO=0` | **limpa** | 5,59 µs |
| `LARECOMP_NO_DYN_VI=1` | manchas | 5,77 µs |

Logs de 29/11 19:56, 19:58 e 20:01; as três juntas (28/11 07:45) também limpas.

## A causa e a correção

`stage_set` reaproveita o descriptor set do último draw do mesmo estágio quando as entradas são as mesmas (upstream
51e5275, #78, "set memo"; medido no POCO F7 Ultra). No Odin 2, com o heap na GPU (o nosso automático da 740) e o teste
da janela de constant buffers nos shaders (o nosso, de volta na .28), algum draw recebe um set que não é o dele. Não
achei o campo que falta na chave; o ganho medido aqui é nenhum (5,59 µs sem contra 5,96 µs com), então ele fica
**desligado por padrão**, como na .24, que não tinha o reaproveitamento. `LARECOMP_SET_MEMO=1` liga (teste);
`LARECOMP_AB=<n>:setmemo` alterna.

## Atualização

- Instala por cima da .28 (versionCode 32). Nada é recompilado.
- Pode apagar `LARECOMP_SET_MEMO=0` (e as outras do teste) das Variáveis do driver: agora é o padrão.

## Validação

- Host: `test_translate_ops.sh` 36/0, `test_native_timing_fixes.py`, `test_romfs_build.py`,
  `test_android_log_policy.py`, `test_native_fg_policy.py`, `test_render_sigs.py`, `test_fg_pacing.c`.
- `assembleRelease` assinado, certificado conferido, versionCode 32.
- Aparelho: a configuração da .29 é a do teste com `LARECOMP_SET_MEMO=0`, que o Rick confirmou limpa.
- Driver: não é do Turnip (o defeito de origem, a imagem lavada, era igual no driver da Qualcomm), então não vai para o
  agente do Turnip.
