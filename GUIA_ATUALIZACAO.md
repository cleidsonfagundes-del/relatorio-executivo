# 📊 GUIA DE ATUALIZAÇÃO DE DADOS

Este documento facilita a atualização dos dados do relatório quando você tiver novos números.

---

## 🎯 COMO ATUALIZAR OS DADOS

### 1. KPIs Principais (Dashboard)

**Arquivo**: `index.html`  
**Localização**: Procure por `<div class="kpi-grid">`

```html
<!-- Meta Mensal -->
<div class="kpi-value">R$ 500k</div>

<!-- Realizado Médio -->
<div class="kpi-value">R$ 360k</div>

<!-- Ticket Médio -->
<div class="kpi-value">R$ 7,5k</div>

<!-- Conversão -->
<div class="kpi-value">21%</div>

<!-- Coverage Gross -->
<div class="kpi-value">2.0x</div>

<!-- Coverage Commit -->
<div class="kpi-value">0.8x</div>

<!-- Headcount -->
<div class="kpi-value">8</div>

<!-- Score Maturidade -->
<div class="kpi-value">1.97/5</div>
```

---

### 2. Gráfico: Evolução do Modelo

**Arquivo**: `js/charts.js`  
**Localização**: Procure por `new Chart(ctxEvolucao`

```javascript
datasets: [
    {
        label: 'Modelo Anterior (Mid-Market)',
        data: [12000, 28, 4, 100],  // [Ticket, Conversão%, AEs, Atingimento%]
    },
    {
        label: 'Modelo Atual (Híbrido)',
        data: [7500, 21, 8, 72],    // [Ticket, Conversão%, AEs, Atingimento%]
    }
]
```

---

### 3. Scorecard - Notas das Dimensões

**Arquivo**: `index.html`  
**Localização**: Procure por `<table class="scorecard-table">`

**Dimensões e suas notas atuais**:
1. ICP: 2 (Peso 2x)
2. Headcount: 2 (Peso 2x)
3. Pipeline: 1 (Peso 2x)
4. CRM: 2 (Peso 1.5x)
5. Pessoas: 2 (Peso 2x)
6. Remuneração: 1 (Peso 2x)
7. Produto: 3 (Peso 1x)
8. Pós-venda: 3 (Peso 1.5x)
9. Concorrência: 2 (Peso 1x)
10. Estratégia: 2 (Peso 2x)
11. Ramp-up: 2 (Peso 1.5x)
12. Governança: 1 (Peso 2x)

**Para recalcular o score**:
1. Multiplique nota × peso
2. Some todos os valores
3. Divida pela soma dos pesos
4. Fórmula: (Σ nota×peso) ÷ (Σ pesos)

**Atualizar também no gráfico radar** (`js/charts.js`):
```javascript
data: [2, 2, 1, 2, 2, 1, 3, 3, 2, 2, 2, 1],  // Notas das 12 dimensões
```

---

### 4. Impacto Financeiro

**Arquivo**: `index.html`  
**Localização**: Seção "Impacto Financeiro"

**Perda Realizada**:
```html
<div class="financial-value">R$ 1.680.000</div>
<!-- Cálculo: (Meta - Realizado) × 12 meses -->
```

**Upside por Conversão**:
```html
<div class="financial-value">R$ 1.260.000</div>
<!-- Cálculo: (Conv. Nova - Conv. Atual) × Propostas × Ticket × 12 -->
```

**Atualizar também no gráfico** (`js/charts.js`):
```javascript
data: [1680000, 1260000, 2940000],  // [Perda, Upside, Total]
```

---

### 5. Dados Coletados (Info Box)

**Arquivo**: `index.html`  
**Localização**: Procure por `<div class="info-box">`

```html
<div class="info-value">R$ 500k novo MRR/mês</div>    <!-- Meta -->
<div class="info-value">R$ 360k novo MRR/mês</div>    <!-- Realizado -->
<div class="info-value">R$ 7,5k MRR</div>              <!-- Ticket -->
<div class="info-value">21%</div>                      <!-- Conversão -->
<div class="info-value">1,8x – 2,2x</div>              <!-- Coverage Gross -->
<div class="info-value">0,7x – 0,9x</div>              <!-- Coverage Commit -->
```

---

## 📝 TEMPLATES DE TEXTO

### Frase-Síntese
**Localização**: Seção Diagnóstico, `highlight-box`

```html
<p class="big-text">"Você expandiu volume sem engenharia de eficiência."</p>
```

### Elevator Pitch
**Localização**: Seção Diagnóstico

Atualize o texto principal mantendo a estrutura:
- Problema identificado
- Consequências observadas
- Soluções propostas

---

## 🔢 FÓRMULAS ÚTEIS

### Coverage Necessário
```
Coverage = Meta ÷ (Win Rate × Ticket Médio)

Exemplo:
Meta: R$ 500.000
Win Rate: 21% (0.21)
Ticket: R$ 7.500

Coverage = 500.000 ÷ (0.21 × 7.500)
         = 500.000 ÷ 1.575
         = 317 propostas necessárias

Se pipeline atual = 60 propostas
Coverage Real = 60 ÷ 25 = 2.4x

Coverage Ideal = 317 ÷ 25 = 12.7x
```

### Score Ponderado
```
Score = Σ(Nota × Peso) ÷ Σ(Pesos)

Exemplo:
ICP: 2 × 2 = 4
Pipeline: 1 × 2 = 2
... (todas as 12 dimensões)

Soma ponderada = 37.5
Soma pesos = 19

Score = 37.5 ÷ 19 = 1.97
```

### Perda Realizada (ARR)
```
Perda Mensal = Meta - Realizado
Perda Anual (ARR) = Perda Mensal × 12

Exemplo:
Meta: R$ 500.000
Realizado: R$ 360.000
Perda Mensal = R$ 140.000
Perda ARR = R$ 140.000 × 12 = R$ 1.680.000
```

### Upside por Conversão
```
Upside Mensal = (Conv_Nova - Conv_Atual) × Propostas × Ticket
Upside Anual = Upside Mensal × 12

Exemplo:
Conv_Nova: 28% (0.28)
Conv_Atual: 21% (0.21)
Diferença: 7% (0.07)
Propostas/mês: 200
Ticket: R$ 7.500

Upside Mensal = 0.07 × 200 × 7.500 = R$ 105.000
Upside Anual = R$ 105.000 × 12 = R$ 1.260.000
```

---

## 🎨 PERSONALIZAÇÃO VISUAL

### Alterar Cor de Status

**Arquivo**: `css/style.css`

```css
/* Cores de KPI */
.kpi-danger { border-left-color: #ef4444; }     /* Vermelho */
.kpi-warning { border-left-color: #f59e0b; }    /* Amarelo */
.kpi-success { border-left-color: #10b981; }    /* Verde */
.kpi-info { border-left-color: #3b82f6; }       /* Azul */
```

### Alterar Cores dos Gráficos

**Arquivo**: `js/charts.js`

```javascript
backgroundColor: 'rgba(239, 68, 68, 0.7)',  // Vermelho com transparência
borderColor: 'rgba(239, 68, 68, 1)',        // Vermelho sólido
```

**Paleta de cores disponíveis**:
- Vermelho: `rgba(239, 68, 68, X)`
- Amarelo: `rgba(245, 158, 11, X)`
- Verde: `rgba(16, 185, 129, X)`
- Azul: `rgba(59, 130, 246, X)`
- Azul Escuro: `rgba(30, 64, 175, X)`

Onde X = transparência (0.1 a 1.0)

---

## ✅ CHECKLIST DE ATUALIZAÇÃO

Quando atualizar os dados, siga esta ordem:

- [ ] 1. Atualizar KPIs do Dashboard (HTML)
- [ ] 2. Atualizar dados do gráfico Evolução (JS)
- [ ] 3. Atualizar notas do Scorecard (HTML e JS)
- [ ] 4. Recalcular Score Final
- [ ] 5. Atualizar Impacto Financeiro (HTML e JS)
- [ ] 6. Revisar Frase-Síntese
- [ ] 7. Atualizar Elevator Pitch
- [ ] 8. Revisar TOP 3 Ações (se necessário)
- [ ] 9. Atualizar Roadmap (se timeline mudar)
- [ ] 10. Revisar Mapa de Riscos
- [ ] 11. Testar todos os gráficos
- [ ] 12. Verificar responsividade
- [ ] 13. Testar impressão

---

## 🐛 TROUBLESHOOTING

### Gráficos não aparecem
1. Verifique se Chart.js está carregando (abra DevTools → Network)
2. Confira se os IDs dos canvas estão corretos
3. Verifique se há erros no console

### Dados não atualizam
1. Limpe o cache do navegador (Ctrl + F5)
2. Verifique se salvou os arquivos corretamente
3. Confirme que editou o arquivo certo (HTML ou JS)

### Score errado
1. Recalcule manualmente: Σ(nota×peso) ÷ Σ(pesos)
2. Verifique se todos os pesos estão corretos
3. Confirme que atualizou tanto HTML quanto JS

---

## 📞 SUPORTE

Dúvidas sobre fórmulas ou cálculos?
- Revise a seção de Fórmulas acima
- Consulte o README.md principal
- Verifique exemplos no código

---

**Última atualização**: Fevereiro 2026  
**Versão**: 1.0.0
