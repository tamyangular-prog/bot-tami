================================================================================
                    BOT LU v1.0 - ESPAÇO TS
                 GUIA RÁPIDO DE DEPLOYMENT
================================================================================

🚀 COMECE EM 3 PASSOS:

1. INSTALAR DEPENDÊNCIAS:
   ssh seu_usuario@bot-tami.site
   cd /home/seu_usuario/public_html/bot-hostinger
   npm install

2. INICIAR BOT COM PM2:
   pm2 start index.js --name "BotLu"
   pm2 startup
   pm2 save

3. ACESSAR PAINEL:
   Navegador: https://bot-tami.site/bot-hostinger/painel.html

================================================================================
📋 ARQUIVOS INCLUSOS
================================================================================

index.js              ← Bot WhatsApp completo (628 linhas)
painel.html           ← Painel com design Espaço TS (100% responsivo)
package.json          ← Dependências npm
.env                  ← Configurações (ALTERE O TOKEN!)
.gitignore            ← Protege dados sensíveis
README.txt            ← Este arquivo

================================================================================
⚠️ IMPORTANTE ANTES DE PRODUÇÃO
================================================================================

1. ALTERE O TOKEN:
   Abra .env e mude:
   API_TOKEN=bot-lu-default-token-change-me
   
   Para algo seguro (20+ caracteres):
   API_TOKEN=seu-token-unico-e-seguro-2024

2. VERIFIQUE O .env:
   ENABLE_HTTP_CONTROLLER=true
   API_TOKEN=bot-lu-default-token-change-me  ← MUDE ISSO!
   PORT=3000
   NODE_ENV=production

3. CONFIGURE NO PAINEL:
   URL: https://bot-tami.site/bot-hostinger/
   Token: (mesmo que você configurou no .env)
   Clique LIGAR

================================================================================
🔧 COMANDOS ÚTEIS
================================================================================

Ver status:
  pm2 status

Ver logs em tempo real:
  pm2 logs BotLu

Reiniciar bot:
  pm2 restart BotLu

Parar bot:
  pm2 stop BotLu

Remover bot do PM2:
  pm2 delete BotLu

================================================================================
📞 SUPORTE
================================================================================

Se tiver problemas:

1. Verifique os logs:
   pm2 logs BotLu

2. Teste a API manualmente:
   curl https://bot-tami.site/health

3. Verifique a pasta .wwebjs_auth:
   ls -la ~/.wwebjs_auth/  (será criada na primeira execução)

4. Reinicie tudo:
   pm2 restart BotLu

================================================================================
✨ BOT PRONTO PARA PRODUÇÃO
================================================================================

Seu bot está configurado para:
✓ Operação 24h em Hostinger
✓ Auto-restart em caso de queda
✓ Controle remoto via painel.html
✓ Autenticação segura por token
✓ Design profissional Espaço TS

Sucesso! 🎉

