# amaral.31 — medição limpa (carga da cena)

Primeira fase do retorno ao TOTK, sem merge upstream e sem mudar caminho de renderização.
O Medir desempenho (60 s) agora registra, logo após o summary, a carga da cena na janela:
draws, passes e KB de upload por quadro real. Contadores cumulativos em exec.c
(cum_passes/cum_upload_bytes ao lado do cum_draws existente), fotografados no início e no
fim da janela pelo diag. Sem isso, comparar duas sessões mistura cena com otimização,
lição das coletas do BOTW.

Roteiro Odin: atualizar, framegen como de costume, cena densa câmera parada,
Configurações > Arquivos > Medir desempenho (60 s), subir o log. Baseline contra
amaral.30 (30,00 reais/s, GPU 19,22 ms, 01/12) só vale com draws parecidos.
