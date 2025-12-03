🚨 *ALERTA {{severity}}*
{{campaign_name}}
⏰ {{timestamp}}

━━━━━━━━━━━━━━━━━━━━━

{{alert_emoji}} *{{alert_title}}*

{{alert_message}}

━━━━━━━━━━━━━━━━━━━━━

📊 *Dados:*
{{#each data_points}}
• {{label}}: {{value}}
{{/each}}

━━━━━━━━━━━━━━━━━━━━━

{{#if action_taken}}
✅ *Ação automática:*
{{action_taken}}
{{/if}}

{{#if requires_action}}
⚠️ *Ação requerida:*
{{required_action}}

*Responda:*
• "OK" = confirmar
• "PAUSAR" = pausar campanha
• "IGNORAR" = ignorar alerta
{{/if}}
