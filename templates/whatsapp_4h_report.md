📊 *RELATÓRIO 4H*
{{campaign_name}}
📅 {{date}} | ⏰ {{period}}

━━━━━━━━━━━━━━━━━━━━━

💰 *MÉTRICAS DO PERÍODO*
• Spend: ${{spend_4h}}
• Clicks: {{clicks_4h}}
• Conversões: {{conversions_4h}}
• CPA: ${{cpa_4h}}
• Alvo: ${{cpa_target_min}}-${{cpa_target_max}}
• Status: {{status_emoji}} {{status_text}}

━━━━━━━━━━━━━━━━━━━━━

📈 *TENDÊNCIA CPA*
{{#each hourly_trend}}
{{hour}}: ${{cpa}} {{trend_emoji}}
{{/each}}
📉 Direção: {{trend_direction}}

━━━━━━━━━━━━━━━━━━━━━

🔧 *AÇÕES EXECUTADAS*
✅ {{sites_paused}} sites pausados
✅ {{creatives_paused}} criativos pausados
✅ {{bid_adjustments}} ajustes de bid

📋 *Principais:*
{{#each main_actions}}
• {{action_emoji}} {{description}}
{{/each}}

━━━━━━━━━━━━━━━━━━━━━

⭐ *TOP PERFORMERS*

🏆 *Sites:*
{{#each top_sites}}
{{position}}. {{site_name}}
   CPA: ${{cpa}} | {{conversions}} conv
{{/each}}

🎨 *Criativos:*
{{#each top_creatives}}
{{position}}. {{headline}}
   CVR: {{cvr}}% | {{conversions}} conv
{{/each}}

━━━━━━━━━━━━━━━━━━━━━

❌ *PIORES PERFORMERS*
{{#each worst_performers}}
• {{name}}: ${{spend}} gasto, {{conversions}} conv
{{/each}}

━━━━━━━━━━━━━━━━━━━━━

{{#if alerts}}
⚠️ *ALERTAS*
{{#each alerts}}
{{severity_emoji}} {{message}}
{{/each}}

━━━━━━━━━━━━━━━━━━━━━
{{/if}}

💡 *INSIGHTS*
{{insights}}

━━━━━━━━━━━━━━━━━━━━━

{{#if pending_approvals}}
📋 *REQUER SUA APROVAÇÃO*
{{#each pending_approvals}}
{{index}}. {{suggestion}}
{{/each}}

*Responda:*
• "OK" = aprovar todas
• "OK 1,2" = aprovar específicas
• "PAUSAR" = pausar campanha
• "STATUS" = status atual
{{/if}}

━━━━━━━━━━━━━━━━━━━━━

💵 *RESUMO FINANCEIRO*
• Gasto hoje: ${{spend_today}}
• Budget restante: ${{budget_remaining}}
• Projeção EOD: ${{projected_spend}}
• ROI estimado: {{roi_percent}}%

━━━━━━━━━━━━━━━━━━━━━

🤖 Próx relatório: {{next_report}}
