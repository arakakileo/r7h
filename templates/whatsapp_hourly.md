⏰ *OTIMIZAÇÃO HORÁRIA*
{{campaign_name}}
{{timestamp}}

━━━━━━━━━━━━━━━━━━━━━

💰 *ÚLTIMA HORA*
• Spend: ${{spend}}
• Clicks: {{clicks}}
• Conv: {{conversions}}
• CPA: ${{cpa}} {{cpa_status_emoji}}

📊 *HOJE*
• Spend: ${{spend_today}} ({{budget_percent}}%)
• Conv: {{conversions_today}}
• CPA médio: ${{cpa_today}}

━━━━━━━━━━━━━━━━━━━━━

{{#if actions_count}}
🔧 *AÇÕES ({{actions_count}})*
{{#each actions}}
{{action_emoji}} {{action_description}}
{{/each}}
{{else}}
✅ Nenhuma ação necessária
{{/if}}

{{#if alerts}}
━━━━━━━━━━━━━━━━━━━━━

⚠️ *ALERTAS*
{{#each alerts}}
{{alert_emoji}} {{alert_message}}
{{/each}}
{{/if}}

━━━━━━━━━━━━━━━━━━━━━

⏭️ Próx: {{next_check}}
📋 Relatório completo: {{next_full_report}}
