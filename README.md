# Agente Simulador de Compra - Magalu Context

## 🎯 Objetivo
Sistema multi-agente que simula a decisão de compra de um cliente, pesquisando produtos na web e analisando ofertas como um consumidor real.

## 🛠️ Tecnologias
- **Python 3.10+**
- **CrewAI** - Orquestração de agentes
- **Vertex AI (Gemini)** - LLM para raciocínio dos agentes
- **Selenium + DuckDuckGo** - Busca na web sem APIs pagas

## 📦 Instalação

### 1. Criar ambiente virtual
```bash
uv venv
source .venv/bin/activate  # Linux/Mac
```

### 2. Instalar dependências
```bash
uv pip install -r requirements.txt
```

### 3. Configurar Vertex AI

#### Autenticação
Seu SA (Service Account) precisa configurar a autenticação do Vertex AI:

**Opção 1: Application Default Credentials (ADC)**
```bash
gcloud auth application-default login
gcloud config set project SEU_PROJECT_ID
```

**Opção 2: Service Account Key**
```bash
export GOOGLE_APPLICATION_CREDENTIALS="/path/to/service-account-key.json"
```

#### Permissões necessárias no IAM:
- `Vertex AI User` ou
- `Vertex AI Service Agent`

### 4. Configurar variáveis de ambiente
Copie e edite o arquivo `.env`:
```bash
cp .env.example .env
```

Edite o `.env` com suas configurações:
```env
VERTEX_PROJECT_ID=seu-projeto-gcp
VERTEX_LOCATION=us-central1
VERTEX_MODEL_NAME=gemini-1.5-flash
```

## 🚀 Execução

```bash
python main.py
```

Digite o produto desejado (ex: "Colchão", "Smart TV 50 polegadas") e aguarde os agentes trabalharem.

## 🤖 Arquitetura dos Agentes

### Agente 1: Researcher (Pesquisador de Mercado)
- **Função:** Busca ofertas na web usando Selenium/DuckDuckGo
- **Output:** Lista de 3-5 ofertas com Título, Preço, Loja e Link

### Agente 2: Shopper Persona (Simulador de Cliente)
- **Função:** Analisa as ofertas e simula decisão de compra
- **Output:** Relatório em primeira pessoa com:
  1. O que eu vejo
  2. Meu raciocínio
  3. Gatilho de interesse
  4. Decisão final

## 🔧 Troubleshooting

### ChromeDriver não encontrado
O código busca o driver em `chromedriver-linux64/chromedriver`. Certifique-se de baixar o ChromeDriver compatível com sua versão do Chrome:
```bash
google-chrome --version
# Baixe o driver correspondente em: https://chromedriver.chromium.org/
```

### Vertex AI - Erro de autenticação
```bash
# Verifique se está autenticado
gcloud auth application-default print-access-token

# Verifique o projeto configurado
gcloud config get-value project
```

### Busca não retorna resultados
O DuckDuckGo pode bloquear requisições automatizadas. Tente:
1. Desabilitar o modo headless em `custom_tools.py` (comente a linha `options.add_argument('--headless=new')`)
2. Aumentar o tempo de espera (altere `time.sleep(4)` para `time.sleep(6)`)

## 📝 Notas
- A busca web é local via Selenium (não usa APIs pagas)
- O LLM (Vertex AI) é chamado remotamente (requer internet)
- Logs de debug são salvos em `/tmp/search_debug.png` e `/tmp/search_debug.html`
# comprador
