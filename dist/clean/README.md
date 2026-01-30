# Bot Lu - Recepcionista WhatsApp
## Espaço TS

Bot WhatsApp automatizado para atender clientes do salão Espaço TS.

### 🚀 Instalação Rápida

```bash
# 1. Instalar dependências
npm install

# 2. Configurar .env
# Edite o arquivo .env e altere API_TOKEN

# 3. Iniciar o bot
npm start
```

### 🔧 Configuração

Edite o arquivo `.env`:

```
ENABLE_HTTP_CONTROLLER=true
PORT=3000
API_TOKEN=seu-token-super-secreto-aqui
NODE_ENV=production
```

### 📱 Painel Web

Acesse: `http://localhost:3000/painel.html`

Configure a URL e token para controlar o bot remotamente.

### 🏠 Hostinger

Para deploy na Hostinger:

1. Upload dos arquivos
2. SSH: `npm install`
3. SSH: `pm2 start index.js --name "BotLu"`
4. SSH: `pm2 startup && pm2 save`

### 📚 Documentação

Veja os arquivos:
- `PRODUCTION_READY.md` - Melhorias implementadas
- `GUIA_FINAL.md` - Passo a passo completo
- `HOSTINGER_GUIA.md` - Guia técnico Hostinger

### ⚠️ Importante

- **Mude o API_TOKEN antes de usar em produção**
- Use HTTPS sempre
- Não compartilhe .env
- Faça backup de .wwebjs_auth/

### 🎨 Design

Painel visual com identidade Espaço TS:
- Cores: Bege, Off-white, Grafite, Dourado, Verde oliva
- Responsivo para mobile
- Elegância feminina e profissional

### 📞 Suporte

Consulte os guias de deployment inclusos no projeto.

---

**Versão:** 1.0  
**Data:** Janeiro 2026  
**Status:** Production Ready
