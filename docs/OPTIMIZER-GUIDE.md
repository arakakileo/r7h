# Campaign Optimizer - Guia Completo

## Visão Geral

O Campaign Optimizer é um sistema de otimização automatizada de campanhas de Native Ads (Revcontent) que utiliza GPT-5 mini para tomar decisões inteligentes de otimização a cada hora, mantendo o gestor informado via WhatsApp.

### Características Principais

- **Otimização horária** com reasoning level "low" (economia de tokens)
- **Relatórios detalhados a cada 4 horas** com reasoning level "medium"
- **Integração WhatsApp** via Evolution API
- **Comandos interativos** para controle em tempo real
- **Limites de segurança** para evitar mudanças drásticas

---

## Modelo de IA

### GPT-5 mini

| Configuração | Valor |
|--------------|-------|
| Modelo | `gpt-5-mini` |
| Context Window | 400K tokens |
| Reasoning (horário) | `low` |
| Reasoning (4h report) | `medium` |
| Temperature | 0.3 |

### Custo Estimado

| Item | Quantidade | Custo |
|------|------------|-------|
| Análises horárias | 720/mês | ~$2.50 |
| Relatórios 4h | 180/mês | ~$1.25 |
| **Total mensal** | - | **~$3.75** |

---

## Thresholds de Otimização

### CPA Target

```
Mínimo: $120
Ideal:  $130
Máximo: $140
```

### Regras de Sites (Widget ID)

| Condição | Ação | Threshold |
|----------|------|-----------|
| Spend alto sem conversão | PAUSAR | Spend > $280 (2x CPA), 0 conv |
| Tráfego fake | BLACKLIST | CTR > 0.5%, CVR = 0%, Spend > $200 |
| Performance excelente | BID +15% | CPA < $96 (80% alvo), 3+ conv |
| Performance ruim | BID -10% | CPA $140-$210 (100-150% alvo) |
| CPA muito alto | PAUSAR | CPA > $210 (150% alvo), 5+ conv |

### Regras de Criativos

| Condição | Ação | Threshold |
|----------|------|-----------|
| CTR baixo | PAUSAR | CTR < 0.08%, 10k+ impressões |
| Sem conversão | PAUSAR | Spend > $300, 0 conv |
| Winner | MARCAR | CVR > 1.5x média, 5+ conv |

### Limites de Segurança (Por Hora)

| Limite | Valor |
|--------|-------|
| Ajuste máximo de bid | ±20% |
| Sites pausados | máx 5 |
| Criativos pausados | máx 3 |
| Spend mínimo para pausar site | $50 |
| Spend mínimo para pausar criativo | $100 |
| Conversões mínimas para bid+ | 3 |

---

## Fluxo de Operação

### A Cada Hora (Reasoning: Low)

```
1. Coletar métricas da última hora via API Revcontent
2. Enviar para GPT-5 mini com prompt de análise
3. Receber JSON com ações recomendadas
4. Executar ações dentro dos limites de segurança
5. Enviar resumo via WhatsApp
6. Logar todas as decisões
```

### A Cada 4 Horas (Reasoning: Medium)

```
1. Coletar métricas das últimas 4 horas
2. Coletar histórico de ações executadas
3. Enviar para GPT-5 mini com prompt de relatório
4. Gerar análise profunda com insights
5. Identificar padrões e tendências
6. Enviar relatório completo via WhatsApp
7. Aguardar aprovações se necessário
```

---

## Comandos WhatsApp

O gestor pode interagir com o sistema via WhatsApp:

| Comando | Ação |
|---------|------|
| `OK` | Aprovar todas as sugestões pendentes |
| `OK 1,2,3` | Aprovar sugestões específicas |
| `PAUSAR` | Pausar campanha imediatamente |
| `RETOMAR` | Retomar campanha pausada |
| `STATUS` | Solicitar status atual da campanha |
| `DETALHE site_xyz` | Mais informações sobre um site |
| `DETALHE ad_123` | Mais informações sobre um criativo |
| `UNDO` | Reverter última ação executada |

---

## Estrutura de Arquivos

```
/r7h
├── /config
│   ├── optimizer-config.json      # Configurações principais
│   └── data-structures.json       # Estruturas de dados
├── /prompts
│   └── campaign-optimizer-system.md  # System prompts
├── /templates
│   ├── whatsapp_hourly.md         # Template resumo horário
│   ├── whatsapp_4h_report.md      # Template relatório 4h
│   └── whatsapp_alert.md          # Template alertas
└── /docs
    └── OPTIMIZER-GUIDE.md         # Este documento
```

---

## Configuração da Evolution API

### Variáveis de Ambiente

```env
EVOLUTION_API_URL=https://seu-servidor.com
EVOLUTION_API_KEY=sua_api_key
EVOLUTION_INSTANCE=optimizer-bot
WHATSAPP_RECIPIENT=5511999999999
```

### Exemplo de Envio

```javascript
// Enviar mensagem via Evolution API
async function sendWhatsAppMessage(message) {
  const response = await fetch(`${EVOLUTION_API_URL}/message/sendText/${EVOLUTION_INSTANCE}`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'apikey': EVOLUTION_API_KEY
    },
    body: JSON.stringify({
      number: WHATSAPP_RECIPIENT,
      text: message
    })
  });
  return response.json();
}
```

---

## Configuração da API Revcontent

### Endpoints Utilizados

| Endpoint | Método | Descrição |
|----------|--------|-----------|
| `/stats/campaign` | GET | Métricas da campanha |
| `/stats/widgets` | GET | Performance por site |
| `/stats/ads` | GET | Performance por criativo |
| `/campaigns/{id}/widgets/{wid}` | PUT | Ajustar bid de site |
| `/campaigns/{id}/widgets/{wid}/pause` | POST | Pausar site |
| `/campaigns/{id}/ads/{aid}/pause` | POST | Pausar criativo |

### Variáveis de Ambiente

```env
REVCONTENT_API_URL=https://api.revcontent.com/v2
REVCONTENT_CLIENT_ID=seu_client_id
REVCONTENT_CLIENT_SECRET=seu_client_secret
```

---

## Níveis de Alerta

### Crítico (🔴)

- CPA > 180% do alvo por 2+ horas consecutivas
- Budget 100% consumido antes do fim do dia
- 0 conversões nas últimas 4+ horas com spend > $500
- Campanha pausada automaticamente

### Atenção (🟡)

- CPA > 150% do alvo
- Budget > 80% consumido
- 0 conversões na última hora com spend > $150
- Site top performer pausado por engano

### Informativo (🟢)

- CPA dentro do alvo
- Novo winner identificado
- Otimização concluída com sucesso

---

## Boas Práticas

### O que o Otimizador FAZ bem:

✅ Pausar sites/criativos com performance ruim comprovada
✅ Identificar e proteger winners
✅ Ajustar bids de forma conservadora
✅ Manter o gestor informado
✅ Respeitar limites de segurança

### O que o Otimizador NÃO FAZ:

❌ Criar novos criativos (apenas sugere)
❌ Mudanças drásticas de bid (>20%)
❌ Pausar campanha sem aprovação (exceto crítico)
❌ Decisões com dados insuficientes
❌ Otimizações baseadas em "feeling"

---

## Troubleshooting

### Problema: Muitos sites sendo pausados

**Causa provável**: Threshold muito agressivo
**Solução**: Aumentar `min_spend_before_site_pause` no config

### Problema: CPA subindo mesmo com otimização

**Causa provável**: Problema externo (oferta, LP, tracking)
**Solução**: Verificar manualmente, não é problema do otimizador

### Problema: Poucos relatórios chegando

**Causa provável**: Evolution API offline ou número incorreto
**Solução**: Verificar logs e configuração do WhatsApp

---

## Changelog

### v1.0.0 (2025-12-03)
- Versão inicial
- Suporte a Revcontent
- Integração WhatsApp via Evolution API
- GPT-5 mini com reasoning levels
