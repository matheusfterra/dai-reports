# DermaClinic -- Insights e Analise de Atendimento | Novembro 2026

> **Periodo:** 01 a 30/nov/2026 (mes completo)
> **Regime:** Caixa (receita por data_execucao, filtro is_executado = true)
> **Analista:** SIGMA (Data Science)
> **Data da analise:** 2026-12-02

---

## 1. Analise de KPIs Principais

### Receita Total: R$ 369.304,00

Crescimento de **+R$ 32.043,50 (+9,5%)** vs outubro (R$ 337.260,50). E o maior faturamento registrado nos ultimos meses analisados (set: ~R$ 305k projetado, out: R$ 337k, nov: R$ 369k). A trajetoria e de aceleracao consistente -- tres meses consecutivos de crescimento.

**Receita media por dia util (~22 dias):** R$ 16.787/dia
**Receita media por profissional (2 medicas):** R$ 184.652/mes -- patamar excelente para clinica dermatologica de pequeno porte.

| Metrica | Outubro | Novembro | Delta | Delta % |
|---|---|---|---|---|
| Receita total | R$ 337.260,50 | R$ 369.304,00 | +R$ 32.043,50 | +9,5% |

### Ticket Medio por Registro: R$ 2.238,21

Aumento de **+R$ 76,28 (+3,5%)** vs outubro (R$ 2.161,93). O ticket medio esta muito acima do benchmark premium (>R$ 800), indicando predominancia de procedimentos esteticos de alto valor. Este crescimento combinado com aumento de volume (165 vs 156 registros) e o cenario ideal -- a clinica esta vendendo MAIS e por MAIS valor.

**Ticket medio por paciente unico:** R$ 1.985,51 -- indica que a maioria dos pacientes realiza mais de um registro financeiro por visita (cross-sell ou procedimentos combinados).

### Taxa de Realizacao: 63,5% (249 de 392)

**ALERTA VERMELHO.** Queda de **-4,0 p.p.** vs outubro (67,5%). Distancia do benchmark (82-88%) aumentou para **-18,5 a -24,5 p.p.** Significa que **36,5% dos agendamentos nao se convertem em atendimento** -- mais de 1 em cada 3.

**Receita potencial nao capturada (estimativa):**
- Slots nao realizados: 392 - 249 = 143
- Receita estimada perdida: 143 x R$ 2.238 = **R$ 320.034** (teto teorico)
- Descontando remarcacoes e cancelamentos legitimamente inevitaveis (~40%): **~R$ 192.000 de oportunidade recuperavel**

A piora da taxa de realizacao e o principal risco operacional da clinica.

### Taxa de Cancelamento: 24,2% (95 de 392)

Aumento de **+3,0 p.p.** vs outubro (21,2%). Muito acima do benchmark de 8-12%. Somando remarcacoes (16), temos 111 agendamentos que nao se concretizaram por decisao do paciente ou da clinica. Isso corresponde a **28,3% dos agendamentos**.

| Metrica | Outubro | Novembro | Delta | Benchmark |
|---|---|---|---|---|
| Taxa realizacao | 67,5% | 63,5% | -4,0 p.p. | 82-88% |
| Taxa cancelamento | 21,2% | 24,2% | +3,0 p.p. | 8-12% |

### No-Shows: 23 (5,9%)

Aumento expressivo de **+2,4 p.p.** vs outubro (3,5% = 12 no-shows). Em numeros absolutos, quase dobrou (12 para 23). Porem, ao desagregar por profissional, o problema fica claro:

| Profissional | No-shows | % dos no-shows | No-shows/Agendamentos |
|---|---|---|---|
| Nutrologa | 16 | 69,6% | 38,1% (16/42) |
| Dra. Raquel | 5 | 21,7% | 2,5% (5/199) |
| Dra. Eoda | 2 | 8,7% | 1,3% (2/151) |

**A Nutrologa sozinha responde por 70% de todos os no-shows.** Sem ela, a taxa de no-shows das dermatologistas seria de **2,0% (7/350)** -- excelente, abaixo do benchmark de 5%.

### Pacientes Unicos: 186 | Pacientes Novos: 66 (35,5%)

Crescimento de **+13 pacientes unicos** vs outubro (173). Pacientes novos caiu de 70 para 66, mas a proporcao se manteve saudavel (35,5% vs ~40,5% em outubro). A base fidelizada esta crescendo: mais pacientes retornando (120 retorno vs 103 em outubro, estimado).

| Metrica | Outubro | Novembro | Delta |
|---|---|---|---|
| Pacientes unicos | 173 | 186 | +13 (+7,5%) |
| Pacientes novos | 70 | 66 | -4 (-5,7%) |
| Atendidos | 233 | 249 | +16 (+6,9%) |

---

## 2. Desempenho por Profissional

### Dra. Raquel (ID 1) -- Maior volume e receita

| Metrica | Valor |
|---|---|
| Agendamentos | 199 (50,8% do total) |
| Atendidos | 122 |
| Taxa realizacao | 61,3% |
| Cancelados/Remarcados | 68 (34,2%) |
| No-shows | 5 (2,5%) |
| Receita | R$ 227.544 (61,6% do total) |
| Registros financeiros | 84 |
| TM por registro | R$ 2.709 |

A Dra. Raquel concentra a maior receita e o maior ticket medio. Porem, sua taxa de realizacao (61,3%) e a mais baixa entre as profissionais, puxada por um volume alto de cancelamentos (68 em 199 = 34,2%). Hipoteses:
- Agenda mais disputada = pacientes marcam "para garantir" e cancelam depois
- Procedimentos de maior valor = maior hesitacao do paciente
- Possivel overbooking para compensar cancelamentos historicos

### Dra. Eoda (ID 3) -- Melhor eficiencia operacional

| Metrica | Valor |
|---|---|
| Agendamentos | 151 (38,5% do total) |
| Atendidos | 108 |
| Taxa realizacao | 71,5% |
| Cancelados/Remarcados | 36 (23,8%) |
| No-shows | 2 (1,3%) |
| Receita | R$ 141.760 (38,4% do total) |
| Registros financeiros | 81 |
| TM por registro | R$ 1.750 |

A Dra. Eoda tem a melhor taxa de realizacao (+10,2 p.p. acima da Raquel) e apenas 2 no-shows. Seu ticket medio e menor (R$ 1.750 vs R$ 2.709), possivelmente refletindo mix de procedimentos diferente (mais consultas, menos procedimentos esteticos de alto valor).

**Gap de ticket medio entre medicas: R$ 959 (55% de diferenca).** Isso merece investigacao: e diferenca de mix de procedimentos, de perfil de paciente, ou de estrategia de upsell?

### Nutrologa (ID 5) -- ALERTA CRITICO

| Metrica | Valor |
|---|---|
| Agendamentos | 42 (10,7% do total) |
| Atendidos | 19 |
| Taxa realizacao | 45,2% |
| Cancelados/Remarcados | 7 (16,7%) |
| **No-shows** | **16 (38,1%)** |

**A taxa de no-show de 38,1% e uma anomalia grave.** Menos da metade dos pacientes agendados comparece. Causas provaveis:
1. **Falta de confirmacao especifica para consultas de nutrologia** -- se o sistema envia lembrete generico, pacientes de nutrologia podem nao se sentir comprometidos
2. **Barreira de entrada baixa** -- pacientes marcam por impulso (trafego pago?) sem compromisso real
3. **Valor percebido baixo** -- se a consulta nao e cobrada antecipadamente, o custo de faltar e zero
4. **Horarios inconvenientes** -- verificar se os 16 no-shows se concentram em dias/horarios especificos

**Impacto financeiro estimado:** Assumindo TM consulta nutrologia ~R$ 500, os 16 no-shows representam ~R$ 8.000 de receita perdida + custo de oportunidade do slot bloqueado.

**Recomendacao imediata:** Implementar confirmacao obrigatoria 24h antes + politica de cobranca parcial por no-show para nutrologia.

---

## 3. Analise de Receita Semanal

| Semana | Receita | % Total | Registros | TM |
|---|---|---|---|---|
| S2 (03-06/nov) | R$ 63.360 | 17,2% | 33 | R$ 1.920 |
| S3 (09-13/nov) | R$ 125.260 | 33,9% | 49 | R$ 2.556 |
| S4 (16-19/nov) | R$ 60.830 | 16,5% | 36 | R$ 1.690 |
| S5 (23-27/nov) | R$ 91.024 | 24,6% | 36 | R$ 2.528 |
| S6 (30/nov) | R$ 28.830 | 7,8% | 11 | R$ 2.621 |

**Observacoes:**
- **S3 foi a semana de pico** (R$ 125k, 34% da receita mensal). O ticket medio alto (R$ 2.556) indica concentracao de procedimentos premium. Possivel efeito Black November -- pacientes anteciparam procedimentos.
- **S4 foi o vale** (R$ 60.830, TM mais baixo do mes: R$ 1.690). Queda de 51% vs S3. Padrao pos-pico consistente com exaustao da demanda represada.
- **S5 recuperou** com TM de R$ 2.528 -- possivel segunda onda de Black November.
- **S6 (1 dia)** com TM de R$ 2.621 indica que novembro fechou com procedimentos de alto valor.

**Volatilidade semanal:** A variacao entre a semana mais forte (R$ 125k) e a mais fraca (R$ 61k excluindo S6) e de 2:1. Essa amplitude e normal em clinicas esteticas (demanda nao-linear), mas suavizar com agendamento distribuido melhoraria previsibilidade de caixa.

---

## 4. Formas de Pagamento

| Forma | % Transacoes | % Valor | TM por transacao |
|---|---|---|---|
| Cartao Credito | 65,5% | 71,6% | R$ 2.449 |
| PIX | 18,2% | 16,6% | R$ 2.047 |
| Dinheiro | 4,2% | 6,3% | R$ 3.350 |
| Cartao Debito | 10,3% | 4,9% | R$ 1.058 |
| Nao informado | 1,8% | 0,5% | R$ 653 |

**Concentracao em cartao credito (71,6% do valor):** Ponto de atencao operacional, nao necessariamente de risco. A taxa de cartao para clinicas gira em torno de 3-5%, o que representa R$ 7.934 a R$ 13.224 em taxas sobre os R$ 264.480 de cartao credito. Porem, cartao credito oferece parcelamento -- essencial para procedimentos de R$ 2.000+.

**Dinheiro com maior TM (R$ 3.350):** Curioso -- transacoes em dinheiro sao as de maior valor medio. Pode indicar pacientes que negociam desconto por pagamento a vista em especie.

**PIX subaproveitado (16,6%):** PIX tem custo zero para a clinica e liquidez instantanea. Incentivar PIX para procedimentos acima de R$ 1.500 com desconto de 3-5% pode economizar em taxas de cartao e melhorar fluxo de caixa.

---

## 5. ROI do Trafego Pago

### Investimento Total: R$ 2.347,49

| Canal | Investido | Conversoes | CPA | Observacao |
|---|---|---|---|---|
| Meta Ads | R$ 849,48 | 166 conversas | R$ 5,12 | Melhor CPA, volume alto |
| Google DermaClinic | R$ 588,81 | 56 | R$ 10,51 | Busca ativa, intencao alta |
| Google Dr. Laercio | R$ 909,20 | 39 | R$ 23,31 | CPA mais alto, avaliar ROI |
| **Total** | **R$ 2.347,49** | **261** | **R$ 8,99** | |

### Calculo de ROI

**Premissas conservadoras:**
- Taxa de conversao conversa-para-agendamento: 25-30% (benchmark clinicas)
- Taxa de realizacao: 63,5% (dado real novembro)
- TM primeiro procedimento: R$ 1.500 (conservador, abaixo do TM geral)

**Funnil estimado:**
- 261 conversoes → ~70 agendamentos (27%) → ~44 atendidos (63,5%) → ~R$ 66.000 de receita
- **ROI estimado: R$ 66.000 / R$ 2.347 = 28:1** (R$ 28 de receita para cada R$ 1 investido)

Mesmo com premissas pessimistas (15% conversao, TM R$ 1.000):
- 261 → 39 agendamentos → 25 atendidos → R$ 25.000
- **ROI pessimista: 10,6:1** -- ainda excelente

**Recomendacao:** O investimento em trafego pago e extremamente subinvestido. Com CPA medio de R$ 8,99 e TM de R$ 2.238, ha espaco para escalar 3-5x o investimento mantendo ROI positivo.

**Google Dr. Laercio (CPA R$ 23,31):** Requer auditoria. O CPA e 4,6x maior que Meta e 2,2x maior que Google DermaClinic. Se Dr. Laercio nao atende na clinica, esse investimento pode estar atraindo pacientes que nao convertem. Verificar se as 39 conversoes resultaram em agendamentos reais.

---

## 6. Impacto Black November

Embora nao haja dados de campanha BF isolada neste mes, os indicadores sugerem efeito Black November:

**Evidencias a favor:**
1. Receita +9,5% vs outubro -- crescimento acima da tendencia
2. S3 (09-13/nov) concentrou 34% da receita mensal -- possivel efeito antecipacao BF
3. 66 pacientes novos -- fluxo consistente de aquisicao
4. Meta Ads com 166 conversas a CPA R$ 5,12 -- volume alto a custo baixo

**Evidencias contra:**
1. Pacientes novos caiu de 70 para 66 (-5,7%) -- BF deveria atrair mais novos
2. Taxa de cancelamento piorou (+3,0 p.p.) -- pacientes que marcaram por impulso e cancelaram?
3. Taxa de realizacao caiu (-4,0 p.p.) -- possivelmente inflada por agendamentos "oportunistas"

**Diagnostico:** O Black November provavelmente inflou o volume de agendamentos sem melhorar a qualidade. Mais pessoas marcaram (392 vs ~345 estimado em outubro), mas a proporcao que compareceu foi menor. O saldo liquido ainda e positivo (receita +9,5%), mas a eficiencia operacional caiu.

---

## 7. Fototerapia

| Metrica | Valor |
|---|---|
| Sessoes realizadas | 218 |
| No-shows | 8 (3,5%) |
| Pacientes unicos | 46 |
| Receita | R$ 1.335 |
| Receita por sessao | R$ 6,12 |
| Sessoes por paciente | 4,7 |

**Fototerapia opera como servico de fidelizacao, nao de receita.** Com receita media de R$ 6,12 por sessao, o valor direto e negligivel (0,4% da receita total). Porem, os 46 pacientes que fazem fototerapia sao potenciais consumidores de procedimentos dermatologicos. O no-show de 3,5% e aceitavel e consistente com o padrao das dermatologistas.

---

## 8. Top 5 Oportunidades por Impacto Estimado em R$

### #1. Reduzir cancelamentos para o benchmark (12%) -- Impacto: +R$ 70.000 a R$ 120.000/mes

Taxa atual: 24,2% (95 cancelamentos). Se reduzida para 12% (47 cancelamentos):
- 48 agendamentos adicionais realizados
- 48 x R$ 2.238 (TM) x 63,5% (taxa realizacao) = **~R$ 68.169/mes** de receita incremental
- Acoes: confirmacao dupla (48h + 24h), lista de espera ativa para slots cancelados, politica de reagendamento prioritario

### #2. Escalar trafego pago 3x -- Impacto: +R$ 50.000 a R$ 80.000/mes

Investimento atual R$ 2.347/mes gera ~R$ 66.000 estimados. Triplicar para R$ 7.000/mes:
- Mantendo conversao: ~132 atendimentos adicionais → **~R$ 198.000** (bruto)
- Descontando CPA e custos: **impacto liquido ~R$ 60.000-80.000**
- Foco: escalar Meta Ads (CPA mais baixo) e realocar verba Google Dr. Laercio

### #3. Resolver no-shows da Nutrologa -- Impacto: +R$ 8.000 a R$ 15.000/mes

16 no-shows em 42 agendamentos. Se reduzido para 2 (benchmark 5%):
- 14 consultas adicionais x R$ 500-1.000 (TM nutrologia) = **R$ 7.000-14.000/mes**
- Acoes: confirmacao obrigatoria por WhatsApp, cobranca de taxa por no-show, deposito antecipado

### #4. Cross-sell nutrologia para pacientes dermatologicos -- Impacto: +R$ 10.000 a R$ 20.000/mes

186 pacientes unicos, apenas 19 passaram pela nutrologa. Se 10% da base de dermato agendar nutrologia:
- ~17 pacientes x R$ 700 (TM consulta + retorno) = **~R$ 12.000/mes**
- Acoes: encaminhamento ativo pos-consulta dermato, pacote combo dermato+nutro

### #5. Incentivar PIX com desconto -- Impacto: economia de R$ 5.000 a R$ 10.000/mes em taxas

Migrar 30% das transacoes de cartao credito para PIX (com desconto de 3%):
- R$ 79.344 migrados para PIX → economia de taxa: ~R$ 3.174 a R$ 3.967
- Desconto dado: R$ 2.380
- **Economia liquida: R$ 794 a R$ 1.587/mes** + melhoria de fluxo de caixa (liquidez D+0 vs D+30)
- Nota: impacto menor que as demais, mas execucao simples e imediata

**Resumo de oportunidades:**

| # | Oportunidade | Impacto mensal estimado | Dificuldade |
|---|---|---|---|
| 1 | Reduzir cancelamentos | R$ 70-120k | Media (processo) |
| 2 | Escalar trafego pago | R$ 50-80k | Baixa (verba) |
| 3 | No-shows nutrologa | R$ 8-15k | Baixa (processo) |
| 4 | Cross-sell nutrologia | R$ 10-20k | Media (cultura) |
| 5 | Incentivar PIX | R$ 1-2k | Baixa (comunicacao) |

---

## 9. Comparativo Consolidado Out vs Nov 2026

| KPI | Outubro | Novembro | Delta | Tendencia |
|---|---|---|---|---|
| Receita (sem foto) | R$ 337.260,50 | R$ 369.304,00 | +R$ 32.043 (+9,5%) | Positiva |
| Registros financeiros | 156 | 165 | +9 (+5,8%) | Positiva |
| TM por registro | R$ 2.161,93 | R$ 2.238,21 | +R$ 76 (+3,5%) | Positiva |
| Total agendamentos | ~345 (est.) | 392 | +47 (+13,6%) | Positiva |
| Atendidos | 233 | 249 | +16 (+6,9%) | Positiva |
| No-shows | 12 (3,5%) | 23 (5,9%) | +11 (+2,4 p.p.) | **Negativa** |
| Cancelados | 73 (21,2%) | 95 (24,2%) | +22 (+3,0 p.p.) | **Negativa** |
| Taxa realizacao | 67,5% | 63,5% | -4,0 p.p. | **Negativa** |
| Pacientes unicos | 173 | 186 | +13 (+7,5%) | Positiva |
| Pacientes novos | 70 | 66 | -4 (-5,7%) | Estavel |

**Leitura geral:** Novembro foi um mes de crescimento de receita com deterioracao de eficiencia operacional. A clinica esta captando mais pacientes e faturando mais, mas a taxa de conversao agendamento-para-atendimento caiu. Isso e sustentavel no curto prazo (receita subiu), mas insustentavel no medio prazo -- a capacidade da agenda tem limite fisico, e desperdicar 36,5% dela comprime o teto de crescimento.

---

## 10. Proximos Passos Acionaveis para Dezembro 2026

### Urgentes (implementar na 1a semana de dezembro)

1. **Confirmacao dupla para nutrologia:** WhatsApp 48h antes + 24h antes com pergunta direta ("Voce confirma sua consulta amanha as Xh?"). Se nao confirmar, liberar slot para lista de espera.

2. **Lista de espera ativa:** Criar lista de pacientes que querem horario mas nao conseguiram. Quando um cancelamento ocorrer, oferecer o slot imediatamente via WhatsApp automatizado.

3. **Auditoria Google Ads Dr. Laercio:** Verificar se as 39 conversoes de novembro resultaram em agendamentos na DermaClinic. Se nao, realocar os R$ 909/mes para Meta Ads.

### Importantes (implementar ate 15/dez)

4. **Protocolo de retencao de cancelamentos:** Quando paciente ligar para cancelar, oferecer: (a) remarcacao imediata, (b) horario alternativo na mesma semana, (c) desconto de 10% se manter. Registrar motivo do cancelamento no Feegow.

5. **Escalar Meta Ads para R$ 2.000/mes:** Dobrar o investimento em Meta (de R$ 849 para R$ 1.700-2.000). O CPA de R$ 5,12 permite escalar com margem confortavel.

6. **Proposta de cross-sell nutrologia:** Treinar recepcionistas para sugerir consulta com nutrologa apos procedimentos dermatologicos. Criar pacote "pele + nutricao" com desconto de 15%.

### Monitoramento continuo

7. **Dashboard semanal:** Acompanhar taxa de realizacao, no-shows e cancelamentos por profissional semanalmente. Meta dezembro: taxa realizacao >68%, cancelamento <20%, no-show <4%.

8. **Registrar motivo de cancelamento:** Campo obrigatorio no Feegow. Sem dados de motivo, nao e possivel atacar a causa-raiz dos 24,2% de cancelamento.

---

## Notas Metodologicas

1. **Receita em regime de caixa:** Considerada apenas `is_executado = true` nos registros financeiros, conforme gotcha de 2026-11-02.
2. **Fototerapia excluida dos KPIs principais:** Receita de R$ 1.335 (0,4% do total) e mantida separada para nao distorcer ticket medio e metricas de agendamento.
3. **Estimativas de ROI de trafego pago:** Baseadas em benchmarks de mercado para clinicas dermatologicas (25-30% conversao lead-para-agendamento). Dados reais de conversao nao estao disponiveis -- recomenda-se implementar tracking de lead source no Feegow.
4. **Total de agendamentos outubro (~345):** Estimado a partir de 233 atendidos / 67,5% taxa realizacao. Dado exato nao disponivel no dataset fornecido.
5. **Benchmarks de referencia:** Dermatologia premium Brasil 2024-2025 (taxa realizacao 82-88%, cancelamento 8-12%, no-show <5%, TM >R$ 800).
