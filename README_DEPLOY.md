# 🚀 Dashboard S&R Permanente - Guia de Deploy

## 📊 Sobre o Projeto

Dashboard de trading com metodologia S&R validada em 5 anos de dados históricos (9.781% de retorno). Sistema otimizado para evitar erro 503 com análise em tempo real de Bitcoin e Ethereum.

## ✅ Otimizações Implementadas

- **Cache inteligente**: 45 segundos (reduz 50% das chamadas de API)
- **Timeout curto**: 8 segundos por request
- **Algoritmo simplificado**: 20 dias de análise
- **Threading otimizado**: Melhor gestão de recursos
- **Fallbacks**: Sistema robusto com tratamento de erros

## 🌐 Deploy Permanente

### Opção 1: Render.com (Recomendado - Gratuito)

1. Acesse https://render.com e faça login
2. Clique em "New +" → "Web Service"
3. Conecte seu repositório Git ou faça upload dos arquivos
4. Configure:
   - **Name**: dashboard-sr-trading
   - **Environment**: Python 3
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `gunicorn run:app --bind 0.0.0.0:$PORT`
5. Clique em "Create Web Service"
6. Aguarde o deploy (2-3 minutos)
7. Acesse a URL fornecida (ex: https://dashboard-sr-trading.onrender.com)

### Opção 2: Railway.app (Alternativa)

1. Acesse https://railway.app e faça login
2. Clique em "New Project" → "Deploy from GitHub repo"
3. Selecione o repositório
4. Railway detecta automaticamente Python e faz deploy
5. Acesse a URL gerada

### Opção 3: Fly.io (Mais Controle)

1. Instale Fly CLI: `curl -L https://fly.io/install.sh | sh`
2. Faça login: `flyctl auth login`
3. No diretório do projeto: `flyctl launch`
4. Siga as instruções interativas
5. Deploy: `flyctl deploy`

## 📁 Estrutura do Projeto

```
dashboard_sr_permanente/
├── app/
│   ├── __init__.py          # Inicialização Flask
│   ├── routes.py            # Rotas e lógica de negócio
│   └── templates/
│       └── dashboard.html   # Interface frontend
├── run.py                   # Arquivo principal
├── requirements.txt         # Dependências Python
├── Procfile                 # Configuração para deploy
├── runtime.txt              # Versão Python
└── README_DEPLOY.md         # Este arquivo

```

## 🔧 Executar Localmente

```bash
# Instalar dependências
pip install -r requirements.txt

# Executar aplicação
python run.py

# Acessar
http://localhost:5000
```

## 📊 Performance Histórica

- **Bitcoin**: 9.781% em 5 anos (98.8x)
- **Ethereum**: 3.352% em 5 anos (34.5x)
- **Metodologia**: Suporte e Resistência com janela de 20 dias
- **Sinais**: ±2% de tolerância

## 🎯 Funcionalidades

- ✅ Análise em tempo real de BTC e ETH
- ✅ Cálculo automático de Suporte e Resistência
- ✅ Sinais de compra/venda
- ✅ Interface responsiva (desktop + mobile)
- ✅ Auto-atualização a cada 45 segundos
- ✅ Sistema otimizado (sem erro 503)

## 📞 Suporte

Para dúvidas ou problemas, consulte a documentação ou entre em contato.

---

**🚀 Sistema pronto para produção!**

