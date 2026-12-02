# Novembro 2026 — Log de Correções

Data: 2026-12-02
Responsável: DAI (sessão com Bruno)
Fonte canônica de tráfego: PDF `Analise_de_Performance_01_a_30_de_Novembro_-_Meta_Ads.pdf`
Fonte canônica de atendimento: PostgreSQL `dermaclinic` (tabelas `atendimento_analysis`, `feegow_*`)

---

## meta-ads-nov-2026.html

| # | Campo | Antes | Depois | Fonte |
|---|-------|-------|--------|-------|
| C1 | CPA outubro (delta) | R$6,15 | R$6,11 | PDF pág. 1 |
| C2 | CPA outubro (tabela comparativa) | R$6,15 | R$6,11 | PDF pág. 1 |
| C3 | CPA outubro (texto insight) | R$6,15 | R$6,11 | PDF pág. 1 |

## trafego-pago-nov-2026.html

| # | Campo | Antes | Depois | Fonte |
|---|-------|-------|--------|-------|
| C4 | Quality Score Médio | 4,0/10 | 3,0/10 | DB: AVG(quality_score) WHERE inbox_id=56 AND excluded=false = 3.03 |
| C5 | Válidas | 177 | 176 | DB: COUNT WHERE excluded=false = 176 |
| C6 | Sem resposta humana | 92 | 91 | DB: loss_reason='sem_resposta_humana' = 91 |
| C7 | Leads perdidos operacional | 106 | 105 | 91+14 |
| C8 | Equipe leads | 78 | 71 | DB: primary_attendant='Equipe' = 71 |
| C9 | Equipe score | 2,2 | 1,0 | DB: AVG score Equipe = 1.04 |
| C10 | Daniela leads | 68 | 70 | DB: primary_attendant='Daniela Peixer' = 70 |
| C11 | Daniela conversões | 0 | 2 | DB: converted=true AND primary_attendant='Daniela Peixer' = 2 |
| C12 | Daniela score | 4,2 | 4,1 | DB: AVG score Daniela = 4.10 |
| C13 | Cristiane leads | 21 | 20 | DB: primary_attendant='Cristiane...' = 20 |
| C14 | Alessandra leads | 13 | 14 | DB: primary_attendant='Alessandra' = 14 |
| C15 | Alessandra conversões | 0 | 1 | DB: converted=true AND primary_attendant='Alessandra' = 1 |
| C16 | Alessandra score | 4,9 | 4,4 | DB: AVG score Alessandra = 4.44 |
| C17 | CPL Meta outubro (comparativo) | R$6,15 | R$6,11 | PDF pág. 1 |
| C18 | Score comparativo nov | 4,0 | 3,0 | DB |
| C19 | Delta score | -0,9 | -1,9 | 4.9-3.0 |
| C20 | Texto projeção conversões | 5,9% → ~10 | 4,7% → ~8 | Recalculado com DB |
| C21 | Gráfico doughnut data array | [92,59,14,5,2,5] | [91,59,14,5,3,4] | DB loss_reasons + conversões |
| C22 | Textos de insight (múltiplos) | refs a 78/43%/2,2/68/92/177 | 71/40%/1,0/70/91/176 | DB |

## atendimento-nov-2026.html

| # | Campo | Antes | Depois | Fonte |
|---|-------|-------|--------|-------|
| C23 | Texto composição receita | "receita total R$369.304 composta por Raquel+Eoda+Foto" (soma dá R$370.639) | Separado: "receita dermatológica R$369.304 (Raquel+Eoda) + foto R$1.335 = R$370.639 total" | DB: derma=369.304, foto=1.335 |

## novembro-2026-data.json

Nenhuma correção necessária — JSON já continha `meta_ads.vs_outubro.cpa: 6.11` correto.

---

**Total de correções: 23**
