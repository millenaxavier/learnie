# Guia de Integração com Deco Chat

## Visão Geral
Este documento fornece instruções detalhadas para integrar o Autinosis WhatsApp Bot com a plataforma Deco Chat.

## Pré-requisitos

### 1. Conta no Deco Chat
- Criar conta na plataforma Deco Chat
- Configurar WhatsApp Business API
- Obter credenciais de API

### 2. Servidor em Produção
- Deploy do backend Flask em servidor público
- SSL/HTTPS configurado
- Domínio ou IP público acessível

## Configuração do Webhook

### 1. URL do Webhook
Configure o webhook do Deco Chat para:
```
https://seu-dominio.com/api/whatsapp/webhook
```

### 2. Método HTTP
- **Método**: POST
- **Content-Type**: application/json

### 3. Formato de Dados Esperado
O Deco Chat deve enviar dados no seguinte formato:
```json
{
  "from": "5511999999999",
  "text": "mensagem do usuário",
  "timestamp": "2025-08-03T10:00:00Z",
  "message_id": "unique_message_id"
}
```

### 4. Formato de Resposta
O bot retorna respostas no formato:
```json
{
  "to": "5511999999999",
  "message": "resposta do bot",
  "session_data": {
    "state": "current_state",
    "age_group": "crianca",
    "location": "São Paulo"
  }
}
```

## Configuração no Deco Chat

### 1. Configurar Webhook
```javascript
// Exemplo de configuração no Deco Chat
const webhookConfig = {
  url: "https://seu-dominio.com/api/whatsapp/webhook",
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    "Authorization": "Bearer seu-token-aqui"
  }
};
```

### 2. Configurar Resposta Automática
```javascript
// Configuração para resposta automática
const autoResponse = {
  enabled: true,
  webhook_url: "https://seu-dominio.com/api/whatsapp/webhook",
  timeout: 30000, // 30 segundos
  retry_attempts: 3
};
```

## Fluxo de Integração

### 1. Recebimento de Mensagem
```
WhatsApp → Deco Chat → Webhook → Autinosis Bot
```

### 2. Processamento
```
Autinosis Bot → Processa Mensagem → Gera Resposta
```

### 3. Envio de Resposta
```
Autinosis Bot → Webhook Response → Deco Chat → WhatsApp
```

## Exemplo de Implementação

### 1. Configuração do Webhook no Deco Chat
```python
import requests

def configure_deco_chat_webhook():
    deco_chat_api = "https://api.decochat.com/v1/webhooks"
    
    webhook_data = {
        "url": "https://seu-dominio.com/api/whatsapp/webhook",
        "events": ["message.received"],
        "active": True
    }
    
    headers = {
        "Authorization": "Bearer SEU_TOKEN_DECO_CHAT",
        "Content-Type": "application/json"
    }
    
    response = requests.post(deco_chat_api, json=webhook_data, headers=headers)
    return response.json()
```

### 2. Envio de Mensagem via Deco Chat
```python
def send_message_via_deco_chat(phone_number, message):
    deco_chat_api = "https://api.decochat.com/v1/messages"
    
    message_data = {
        "to": phone_number,
        "type": "text",
        "text": {
            "body": message
        }
    }
    
    headers = {
        "Authorization": "Bearer SEU_TOKEN_DECO_CHAT",
        "Content-Type": "application/json"
    }
    
    response = requests.post(deco_chat_api, json=message_data, headers=headers)
    return response.json()
```

## Modificações Necessárias no Código

### 1. Atualizar Webhook Handler
```python
@whatsapp_bp.route('/webhook', methods=['POST'])
def whatsapp_webhook():
    try:
        data = request.get_json()
        
        # Adaptar para formato do Deco Chat
        phone_number = data.get('from', '')
        message_text = data.get('text', '')
        message_id = data.get('message_id', '')
        
        # Processar mensagem
        response = process_user_message(phone_number, message_text)
        
        # Enviar resposta via Deco Chat API
        send_response_via_deco_chat(phone_number, response["message"])
        
        return jsonify({"status": "success"})
        
    except Exception as e:
        return jsonify({"error": str(e)}), 500
```

### 2. Implementar Envio via Deco Chat
```python
def send_response_via_deco_chat(phone_number, message):
    deco_chat_api = "https://api.decochat.com/v1/messages"
    
    message_data = {
        "to": phone_number,
        "type": "text",
        "text": {
            "body": message
        }
    }
    
    headers = {
        "Authorization": f"Bearer {DECO_CHAT_TOKEN}",
        "Content-Type": "application/json"
    }
    
    try:
        response = requests.post(deco_chat_api, json=message_data, headers=headers)
        return response.json()
    except Exception as e:
        print(f"Erro ao enviar mensagem: {e}")
        return None
```

## Variáveis de Ambiente

### 1. Configurar Credenciais
```bash
# .env
DECO_CHAT_TOKEN=seu_token_aqui
DECO_CHAT_API_URL=https://api.decochat.com/v1
WEBHOOK_SECRET=seu_secret_aqui
```

### 2. Carregar no Flask
```python
import os
from dotenv import load_dotenv

load_dotenv()

DECO_CHAT_TOKEN = os.getenv('DECO_CHAT_TOKEN')
DECO_CHAT_API_URL = os.getenv('DECO_CHAT_API_URL')
WEBHOOK_SECRET = os.getenv('WEBHOOK_SECRET')
```

## Segurança

### 1. Validação de Webhook
```python
import hmac
import hashlib

def validate_webhook_signature(payload, signature, secret):
    expected_signature = hmac.new(
        secret.encode('utf-8'),
        payload.encode('utf-8'),
        hashlib.sha256
    ).hexdigest()
    
    return hmac.compare_digest(signature, expected_signature)
```

### 2. Rate Limiting
```python
from flask_limiter import Limiter
from flask_limiter.util import get_remote_address

limiter = Limiter(
    app,
    key_func=get_remote_address,
    default_limits=["100 per hour"]
)

@whatsapp_bp.route('/webhook', methods=['POST'])
@limiter.limit("10 per minute")
def whatsapp_webhook():
    # código do webhook
```

## Monitoramento e Logs

### 1. Logging
```python
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

@whatsapp_bp.route('/webhook', methods=['POST'])
def whatsapp_webhook():
    logger.info(f"Webhook recebido: {request.get_json()}")
    # processamento
    logger.info(f"Resposta enviada: {response}")
```

### 2. Métricas
```python
from prometheus_client import Counter, Histogram

message_counter = Counter('messages_received_total', 'Total messages received')
response_time = Histogram('response_time_seconds', 'Response time')

@whatsapp_bp.route('/webhook', methods=['POST'])
def whatsapp_webhook():
    message_counter.inc()
    with response_time.time():
        # processamento
```

## Testes

### 1. Teste de Webhook
```python
def test_webhook():
    test_data = {
        "from": "5511999999999",
        "text": "iniciar",
        "message_id": "test_123"
    }
    
    response = requests.post(
        "https://seu-dominio.com/api/whatsapp/webhook",
        json=test_data
    )
    
    assert response.status_code == 200
```

### 2. Teste de Integração
```bash
# Teste via curl
curl -X POST https://seu-dominio.com/api/whatsapp/webhook \
  -H "Content-Type: application/json" \
  -d '{
    "from": "5511999999999",
    "text": "iniciar",
    "message_id": "test_123"
  }'
```

## Troubleshooting

### 1. Problemas Comuns
- **Webhook não recebe dados**: Verificar URL e configuração no Deco Chat
- **Mensagens não são enviadas**: Verificar token e permissões da API
- **Timeout**: Aumentar timeout no Deco Chat ou otimizar processamento

### 2. Debug
```python
@whatsapp_bp.route('/webhook', methods=['POST'])
def whatsapp_webhook():
    print(f"Headers: {dict(request.headers)}")
    print(f"Data: {request.get_json()}")
    # processamento
```

## Deploy em Produção

### 1. Usando Docker
```dockerfile
FROM python:3.11-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .
EXPOSE 5000

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "src.main:app"]
```

### 2. Usando Heroku
```bash
# Procfile
web: gunicorn src.main:app
```

### 3. Usando Railway/Render
```yaml
# railway.toml
[build]
builder = "NIXPACKS"

[deploy]
startCommand = "gunicorn src.main:app"
```

## Próximos Passos

1. **Configurar conta no Deco Chat**
2. **Deploy do backend em produção**
3. **Configurar webhook no Deco Chat**
4. **Testar integração completa**
5. **Monitorar logs e métricas**
6. **Implementar melhorias baseadas no feedback**

---

Para mais informações sobre a API do Deco Chat, consulte a documentação oficial da plataforma.

