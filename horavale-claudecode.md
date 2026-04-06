# HoraVale — Prompt para Claude Code
> Documento completo de implementação

---

## Visão Geral

HoraVale é uma calculadora que revela o valor/hora **real** que um freelancer brasileiro precisa cobrar para sobreviver. A maioria dos freelancers calcula errado — divide o salário desejado por 160 horas e acha que está pronto. O HoraVale desmonta essa ilusão mostrando todos os custos invisíveis: impostos, férias, INSS, tempo ocioso, custos fixos.

O resultado é frequentemente um choque — o freelancer descobre que cobra metade do que deveria.

---

## Stack

- **Arquivo único:** `index.html` com HTML + CSS + Vanilla JS embutidos
- **Zero dependências:** sem npm, sem frameworks, sem CDN obrigatório
- **Sem banco de dados:** dados em `localStorage` para persistir entre sessões
- **100% client-side:** todos os cálculos no browser

---

## Identidade Visual

Esse app faz parte do ecossistema de ferramentas gratuitas do **SeVira** — deve seguir a identidade visual da marca.

**Identidade SeVira:**
- **Cor primária:** verde floresta escuro `#1B4332`
- **Cor secundária:** amarelo dourado `#D4A017`
- **Fundo:** branco `#FFFFFF` com seções em off-white `#F8F9FA`
- **Textos:** cinza escuro `#1F2937`
- **Ícone da marca:** mão segurando coroa. Está em LogoJPG.jpg
- **Tipografia:** sem serifa limpa — Poppins via Google Fonts ou similar com personalidade
- **Estilo:** profissional, moderno, confiável — sem excessos. Cards com sombra leve, bordas arredondadas generosas (12-16px), botões sólidos com hover suave
- **Logo SeVira no header:** "SeVira Ferramentas" com tagline "HoraVale — Calculadora de Valor/Hora"

---

## Conceito do Cálculo

### Por que o freelancer cobra errado

A maioria faz: `salário desejado ÷ horas do mês = valor/hora`

O problema: isso ignora que o freelancer não trabalha 100% do tempo em projetos pagos, não tem férias pagas, paga seus próprios impostos, tem custos fixos e não tem 13º salário.

### A fórmula correta do HoraVale

```
1. RENDA LÍQUIDA DESEJADA
   Quanto você quer colocar no bolso por mês (após todos os descontos)

2. CUSTO REAL MENSAL
   Renda líquida desejada
   + Impostos (MEI: ~5% | Autônomo RPA: ~27.5% | PJ Simples: ~6-15%)
   + INSS (se autônomo: 20% sobre o pró-labore | MEI: R$75,60 fixo)
   + Provisão de férias (renda ÷ 11 meses, reservando 1 mês por ano)
   + Provisão de 13º (renda ÷ 12)
   + Custos fixos mensais (internet, software, equipamento/mês, contador)
   ─────────────────────────────────────────────────────────
   = CUSTO TOTAL MENSAL (quanto precisa faturar)

3. HORAS REALMENTE FATURÁVEIS
   Horas de trabalho por dia × dias úteis por mês
   × taxa de ocupação (% do tempo em projetos pagos)
   ─────────────────────────────────────────────────────────
   = HORAS FATURÁVEIS REAIS

4. VALOR/HORA MÍNIMO
   Custo total mensal ÷ horas faturáveis reais
   ─────────────────────────────────────────────────────────
   = VALOR/HORA QUE VOCÊ PRECISA COBRAR
```

---

## Campos de Input

### Seção 1 — Renda e Regime

| Campo | Tipo | Padrão | Descrição |
|---|---|---|---|
| Renda líquida desejada | Moeda (R$) | R$ 5.000 | Quanto quer colocar no bolso por mês |
| Regime tributário | Select | MEI | MEI / Autônomo (RPA) / PJ Simples Nacional / PJ Lucro Presumido |

### Seção 2 — Tempo de Trabalho

| Campo | Tipo | Padrão | Descrição |
|---|---|---|---|
| Horas de trabalho por dia | Número | 8 | Quantas horas trabalha por dia |
| Dias úteis por mês | Número | 22 | Dias disponíveis para trabalho |
| Taxa de ocupação | Slider % | 70% | % do tempo em projetos pagos (o resto é prospecção, admin, ocioso) |

### Seção 3 — Custos Fixos Mensais

| Campo | Tipo | Padrão | Descrição |
|---|---|---|---|
| Internet | Moeda (R$) | R$ 120 | Plano de internet |
| Softwares e assinaturas | Moeda (R$) | R$ 200 | Adobe, GitHub, etc |
| Equipamento (amortizado) | Moeda (R$) | R$ 150 | Notebook/periféricos ÷ vida útil em meses |
| Contador | Moeda (R$) | R$ 0 | Se tiver contador |
| Outros custos fixos | Moeda (R$) | R$ 0 | Campo livre |

### Seção 4 — Benefícios (que o CLT tem e o freelancer não)

Checkboxes para incluir ou não na conta:
- [ ] Provisão de férias (1 mês por ano)
- [ ] Provisão de 13º salário
- [ ] Reserva para períodos sem projeto (mês seco) — adiciona % extra

---

## Tabela de Impostos por Regime

```javascript
const regimes = {
  mei: {
    nome: "MEI",
    aliquota: 0.05,           // ~5% sobre faturamento
    inss: 75.90,              // valor fixo mensal 2025
    descricao: "Simples, limite R$81k/ano"
  },
  autonomo: {
    nome: "Autônomo (RPA)",
    aliquota: 0.275,          // até 27.5% IR na tabela progressiva
    inss: 0.20,               // 20% sobre rendimento
    descricao: "Sem CNPJ, recolhimento via RPA pelo contratante"
  },
  pj_simples: {
    nome: "PJ — Simples Nacional",
    aliquota: 0.06,           // 6% a 15% dependendo da receita
    inss: 0.11,               // 11% sobre pró-labore
    descricao: "CNPJ, limite R$4.8M/ano, alíquota progressiva"
  },
  pj_presumido: {
    nome: "PJ — Lucro Presumido",
    aliquota: 0.135,          // ~13.5% (IRPJ + CSLL + PIS + COFINS + ISS)
    inss: 0.11,
    descricao: "CNPJ, sem limite de faturamento"
  }
}
```

> Mostrar disclaimer: "Valores aproximados para fins educacionais. Consulte um contador para cálculo preciso."

---

## Resultado — O que exibir

### Card Principal
```
Você precisa cobrar no mínimo:

R$ 187,50 / hora

Para faturar R$ 12.320/mês
E colocar R$ 5.000 no bolso
```

### Breakdown detalhado (expansível)

```
COMPOSIÇÃO DO FATURAMENTO NECESSÁRIO
─────────────────────────────────────
Renda líquida desejada        R$ 5.000,00
+ Impostos (MEI ~5%)          R$   263,16
+ INSS (fixo MEI)             R$    75,90
+ Provisão férias             R$   454,55
+ Provisão 13º                R$   416,67
+ Internet                    R$   120,00
+ Softwares                   R$   200,00
+ Equipamento                 R$   150,00
─────────────────────────────────────
= Faturamento necessário      R$ 6.680,28

HORAS FATURÁVEIS
─────────────────────────────────────
8h/dia × 22 dias = 176h totais
× 70% de ocupação = 123,2h faturáveis

VALOR/HORA MÍNIMO
─────────────────────────────────────
R$ 6.680,28 ÷ 123,2h = R$ 54,22/hora
```

### Comparativo visual
Barra mostrando:
- O que o freelancer provavelmente cobra hoje (campo editável)
- O que deveria cobrar (resultado calculado)
- Diferença em % e em R$/mês

### Insight automático
Texto gerado dinamicamente baseado nos dados:
- Se taxa de ocupação < 60%: "Você passa mais de 40% do tempo sem projetos pagos. Aumentar sua taxa de ocupação é tão importante quanto aumentar seu preço."
- Se impostos > 30% do faturamento: "Seu regime tributário está consumindo muito. Considere conversar com um contador sobre alternativas."
- Se custos fixos > 20% do faturamento: "Seus custos fixos são altos proporcionalmente. Revise assinaturas e equipamentos."

---

## Fluxo do App

```
1. Header com logo SeVira + título HoraVale

2. Formulário em seções colapsáveis:
   → Seção 1: Renda e Regime (aberta por padrão)
   → Seção 2: Tempo de Trabalho (aberta por padrão)
   → Seção 3: Custos Fixos (colapsada, expandir para editar)
   → Seção 4: Benefícios (checkboxes, colapsada)

3. Resultado atualiza em tempo real a cada mudança
   → Sem botão de "calcular" — reativo

4. Botão "Exportar Relatório"
   → Gera HTML completo com todos os dados
   → Usuário imprime como PDF via Ctrl+P

5. Botão "Salvar configuração"
   → Salva todos os inputs em localStorage
   → Na próxima abertura, carrega automaticamente
   → Toast: "Configuração salva ✓"
```

---

## Exportação HTML

O relatório exportado deve conter:

- Header com logo SeVira e data de geração
- Resumo executivo: valor/hora, faturamento necessário, renda líquida
- Tabela de composição do faturamento
- Tabela de horas faturáveis
- Gráfico de pizza simples (CSS puro) mostrando destino de cada R$100 faturado
- Insights automáticos
- Disclaimer legal
- Rodapé: "Gerado pelo HoraVale — Ferramentas SeVira"
- Botão imprimir / salvar PDF via `window.print()`

---

## Persistência (localStorage)

```javascript
// Chave de armazenamento
const STORAGE_KEY = 'horavale_config'

// Estrutura salva
{
  rendaDesejada: 5000,
  regime: 'mei',
  horasPorDia: 8,
  diasUteis: 22,
  taxaOcupacao: 70,
  custos: {
    internet: 120,
    softwares: 200,
    equipamento: 150,
    contador: 0,
    outros: 0
  },
  beneficios: {
    ferias: true,
    decimoTerceiro: true,
    reservaMesSeco: false,
    percentualReserva: 10
  },
  valorAtualCobrado: 0  // campo comparativo
}
```

---

## Responsividade

- Mobile-first
- Em telas pequenas: seções empilhadas, resultado fixo na parte inferior (sticky)
- Em desktop: formulário à esquerda, resultado à direita (two-column)

---

## Disclaimer Obrigatório

Exibir em rodapé do app e do relatório:

> "HoraVale fornece estimativas educacionais baseadas em parâmetros gerais. Alíquotas de impostos variam conforme faturamento, município e atividade. Consulte um contador para cálculo preciso da sua situação."

---

## O que NÃO construir

- Comparação com outros freelancers
- Histórico de cálculos anteriores
- Login ou conta
- Integração com qualquer API externa
- Versão para CLT (foco exclusivo em freelancer/autônomo)

---

## Referência de Estilo — Sistema de Design SeVira

```css
:root {
  --verde: #1B4332;
  --verde-medio: #2D6A4F;
  --verde-claro: #40916C;
  --dourado: #D4A017;
  --dourado-claro: #F4C430;
  --fundo: #FFFFFF;
  --fundo-alt: #F8F9FA;
  --texto: #1F2937;
  --texto-suave: #6B7280;
  --borda: #E5E7EB;
  --sucesso: #10B981;
  --alerta: #F59E0B;
  --erro: #EF4444;
  --sombra: 0 1px 4px rgba(0,0,0,.08);
  --radius: 12px;
}
```

Botão primário: fundo `--verde`, texto branco, hover `--verde-medio`
Botão secundário: borda `--verde`, texto `--verde`, fundo transparente
Destaque numérico: cor `--dourado` para valores em R$
Cards: fundo branco, `border-radius: var(--radius)`, `box-shadow: var(--sombra)`

---

*Documento gerado em 04/04/2026*
