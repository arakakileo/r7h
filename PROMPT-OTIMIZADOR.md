# Prompt para Claude Code - Otimizador de Campanhas Revcontent

Copie o prompt abaixo e cole no Claude Code:

---

```
Quero que você desenvolva um otimizador de campanhas de Native Ads para Revcontent integrado ao meu projeto NativeHubExtension.

## OBJETIVO

Criar um sistema que otimiza campanhas para atingir um CPA-alvo de $120-$140, operando no modelo de compra CPC. O sistema deve:

1. Analisar métricas a cada HORA e tomar decisões de otimização
2. Enviar relatório resumido via WhatsApp (Evolution API) a cada hora
3. Enviar relatório COMPLETO a cada 4 horas
4. Permitir que eu interaja via comandos no WhatsApp

## MODELO DE IA

Use GPT-5 mini com a seguinte configuração:
- Reasoning "low" para análises horárias (economia de tokens)
- Reasoning "medium" para relatórios de 4 horas (análise mais profunda)

## DIMENSÕES DE OTIMIZAÇÃO

### 1. NÍVEL SITE (Widget ID)
- PAUSAR site se: spend > $280 (2x CPA-alvo) sem conversão
- BLACKLIST se: CTR > 0.5% mas CVR = 0% após $200 (tráfego fake)
- BID +15% se: CPA < $96 (80% alvo) com mínimo 3 conversões
- BID -10% se: CPA entre $140-$210 (100-150% alvo)
- PAUSAR se: CPA > $210 (150% alvo) após 5+ conversões

### 2. NÍVEL CRIATIVO (Ad ID)
- PAUSAR se: CTR < 0.08% após 10.000 impressões
- PAUSAR se: spend > $300 sem conversão
- MARCAR WINNER se: CVR > 1.5x média da campanha com 5+ conversões

### 3. NÍVEL TEMPORAL (Dayparting)
- Identificar horários com CPA > 150% do alvo consistentemente (3+ dias)
- Identificar horários com CPA < 80% do alvo para aumentar investimento
- Analisar dias da semana

### 4. NÍVEL DISPOSITIVO
- Separar análise Desktop vs Mobile vs Tablet
- Separar Android vs iOS
- Ajustar bids por dispositivo se diferença de CPA > 30%

## LIMITES DE SEGURANÇA (CRÍTICO)

| Limite | Valor |
|--------|-------|
| Max ajuste de bid por hora | ±20% |
| Max sites pausados por hora | 5 |
| Max criativos pausados por hora | 3 |
| Min spend antes de pausar site | $50 |
| Min spend antes de pausar criativo | $100 |
| Min conversões para ajuste positivo | 3 |

## RELATÓRIO WHATSAPP - HORÁRIO

Formato conciso:

⏰ OTIMIZAÇÃO HORÁRIA
[Nome da Campanha]
[Data/Hora]

💰 ÚLTIMA HORA
• Spend: $XXX
• Clicks: XXX
• Conv: XX
• CPA: $XX.XX [emoji status]

🔧 AÇÕES (X)
• [emoji] [descrição da ação]

⚠️ ALERTAS (se houver)
• [alertas]

⏭️ Próximo: [horário]

## RELATÓRIO WHATSAPP - 4 HORAS

Formato completo com:
- Métricas do período
- Tendência de CPA (gráfico ASCII simples)
- Todas as ações executadas
- Top 3 sites performers
- Top 2 criativos performers
- Piores performers (pausados)
- Alertas
- Insights em 2-3 parágrafos
- Sugestões que requerem minha aprovação
- Comandos disponíveis

## COMANDOS WHATSAPP

O sistema deve aceitar estes comandos via WhatsApp:

| Comando | Ação |
|---------|------|
| OK | Aprovar todas as sugestões pendentes |
| OK 1,2,3 | Aprovar sugestões específicas |
| PAUSAR | Pausar campanha imediatamente |
| RETOMAR | Retomar campanha pausada |
| STATUS | Solicitar status atual |
| DETALHE [site/ad] | Mais informações sobre item |
| UNDO | Reverter última ação |

## INTEGRAÇÕES

### Evolution API (WhatsApp)
- Já tenho uma instância configurada
- Preciso enviar mensagens para meu número pessoal
- Preciso receber e processar comandos que eu enviar

### API Revcontent
- Autenticação OAuth2 (client_id + client_secret)
- Endpoints para buscar métricas e executar ações

### API OpenAI
- GPT-5 mini para análise e decisões
- Tenho API key disponível

## PRINCÍPIOS DE OPERAÇÃO

1. CONSERVADOR por padrão - nunca mudanças drásticas
2. DADOS PRIMEIRO - só decidir com volume estatístico significativo
3. PRESERVE O QUE FUNCIONA - não mexa em sites/criativos dentro do CPA-alvo
4. DOCUMENTE TUDO - cada ação com justificativa baseada em dados
5. SE EM DÚVIDA - recomende e peça minha aprovação em vez de agir

## ESTRUTURA ESPERADA

Organize o código de forma modular:
- Serviço de coleta de dados (Revcontent API)
- Serviço de análise (GPT-5 mini)
- Serviço de execução de ações
- Serviço de notificação (WhatsApp)
- Scheduler (cron jobs)
- Configurações externalizadas (thresholds, API keys, etc.)

## IMPORTANTE

Sou um gestor sênior de native ads. Os relatórios devem ser diretos e objetivos - eu entendo métricas e decisões de otimização. Não precisa explicar o básico, foque nos dados e nas ações.

Comece explorando o projeto existente e me diga como você vai estruturar a implementação.
```

---

## Notas de Uso

1. **Antes de usar**: Certifique-se de que o projeto NativeHubExtension está acessível
2. **API Keys**: Tenha prontas as keys de OpenAI, Revcontent e Evolution API
3. **Ajustes**: Modifique os thresholds conforme sua experiência

## Thresholds Rápidos para Referência

```
CPA Alvo: $120-$140 (ideal $130)

Pausar site: > $280 spend, 0 conv
Blacklist: CTR > 0.5%, CVR = 0%, > $200
Bid +15%: CPA < $96, 3+ conv
Bid -10%: CPA $140-$210
Pausar site: CPA > $210, 5+ conv

Pausar criativo: CTR < 0.08% (10k imp) OU > $300 sem conv
Winner: CVR > 1.5x média, 5+ conv
```

## Custo Estimado GPT-5 mini

~$3.75/mês para análises horárias + relatórios 4h
