# Reexecução da conformidade documental — BPMN v11

TRE-TO, 02/12/2026. O Pregão v11 permite quatro desfechos: contrato, contrato com empenho, apenas empenho e Ata de Registro de Preços. A atividade de emissão da nota é compartilhada; quando a nota encerra o processo, o fluxo não passa pela formalização do contrato. O BPMN de Compra Direta foi mantido.

Foram analisados os mesmos 63 processos e 3.334 documentos distintos da rodada anterior. Em 56 processos havia uma projeção aplicável (32 pregões, inclusive seis de empenho isolado, e 24 compras diretas). Sete casos não possuíam rito/instrumento com projeção aplicável. O marco documental foi observado no corte em 43 dos 56 casos.

Foram usadas dez projeções por rito e instrumento. Para contrato, foram testadas as alternativas com e sem empenho concomitante; selecionou-se a projeção com menos divergências visíveis e, como desempate, a de menor custo PM4Py. Após fixar os ramos inclusivos, as projeções foram convertidas em redes de Petri e verificadas quanto à solidez estrutural. Atividades sem correspondência inequívoca no extrato foram tratadas como silenciosas.

O PM4Py 2.7.23.12 executou os alinhamentos com Dijkstra sem heurística: 210 avaliações candidatas, 168 alinhamentos selecionados (56 casos × três ordens de desempate temporal) e 51 controles semânticos aprovados. O caso sintético de pregão encerrado só por empenho atingiu o fim sem contrato. O PDF é A4 paisagem; ambos os XML foram validados contra o esquema BPMN 2.0.

## Resultados na ordem principal

| Grupo | Processos | Fitness médio | Só log | Só modelo |
|---|---:|---:|---:|---:|
| Total | 56 | 61,92% | 343 | 44 |
| Pregão | 32 | 55,01% | 264 | 31 |
| Compra Direta | 24 | 71,12% | 79 | 13 |
| Pregão: apenas empenho | 6 | 57,85% | 60 | 3 |
| Casos com marco no corte | 43 | 65,17% | 258 | 14 |

Na comparação pareada com a v08, o fitness médio passou de 61,76% para 61,92%; dois casos apresentaram variação. Nenhum processo teve aderência documental integral. Fitness mede aderência aos registros documentais observáveis, não conformidade jurídica. Verificar no SEI o que explica os movimentos de alinhamento continua necessário.

A planilha de validação documental, disponibilizada à parte, mantém os 14 casos e as 74 perguntas originais. Acrescenta as abas Amostra v11 e Alertas v11. Na ordem principal, nenhuma das 74 perguntas mudou de situação binária de alerta. A conferência deve ser registrada na aba Conferencia, colunas F–H.

Para reproduzir: instale pm4py==2.7.23.12 e execute PYTHONHASHSEED=0 python verificar.py a partir do pacote. A pasta fontes contém os BPMN e os dados tratados com códigos técnicos e datas relativas. O pacote não inclui a planilha com identificadores do SEI.
