# Autinosis WhatsApp Bot

## Descrição
Bot de WhatsApp para triagem de autismo baseado em inteligência artificial, integrado com o Deco Chat. O sistema realiza uma triagem de 10 perguntas e fornece recomendações de especialistas com base na probabilidade calculada pelo modelo de ML.

## Funcionalidades

### 🧠 Triagem de Autismo
- Questionário de 10 perguntas adaptado para diferentes faixas etárias:
  - **Criança** (2-12 anos)
  - **Adolescente** (13-17 anos)
  - **Adulto** (18+ anos)
- Cálculo de probabilidade de autismo usando algoritmo de ML
- Interface conversacional via WhatsApp

### 🏥 Recomendação de Especialistas
Sistema de recomendação baseado na probabilidade calculada:

- **0-20%**: Baixa probabilidade - Recomendação opcional de especialistas
- **21-40%**: Probabilidade baixa - Sugestão de consulta
- **41-60%**: Probabilidade média - Recomendação de neurologista e neuropsicólogo
- **61-80%**: Probabilidade média-alta - Recomendação de neurologista e neuropsicólogo
- **81-100%**: Probabilidade alta - Recomendação urgente de neurologista e neuropsicólogo

### 📍 Localização de Especialistas
- Base de dados de especialistas por região (São Paulo, Rio de Janeiro, Belo Horizonte)
- Informações incluem: nome, especialidade, endereço, telefone, convênios e avaliação
- Sistema de normalização de localização para busca eficiente

## Arquitetura

### Backend (Flask)
```
src/
├── main.py                    # Ponto de entrada da aplicação
├── routes/
│   ├── autism_screening.py    # Lógica de triagem de autismo
│   ├── specialists.py         # Sistema de recomendação de especialistas
│   ├── whatsapp_integration.py # Integração com WhatsApp/Deco Chat
│   └── user.py               # Rotas de usuário (template)
├── models/
│   └── user.py               # Modelos de banco de dados
└── static/                   # Arquivos estáticos
```

### APIs Disponíveis

#### Triagem de Autismo
- `GET /api/autism/questions/<age_group>` - Obtém perguntas por faixa etária
- `POST /api/autism/screening` - Processa respostas e calcula probabilidade
- `POST /api/autism/start-conversation` - Inicia conversa de triagem

#### Especialistas
- `POST /api/specialists/recommend` - Recomenda especialistas baseado na probabilidade
- `GET /api/specialists/locations` - Lista localizações disponíveis
- `GET /api/specialists/<location>` - Especialistas por localização
- `POST /api/specialists/add-specialist` - Adiciona novo especialista

#### WhatsApp Integration
- `POST /api/whatsapp/webhook` - Webhook para receber mensagens do Deco Chat
- `POST /api/whatsapp/send-message` - Envia mensagem via WhatsApp (simulação)
- `GET /api/whatsapp/session/<phone_number>` - Obtém estado da sessão
- `GET /api/whatsapp/sessions` - Lista todas as sessões ativas

## Instalação e Configuração

### Pré-requisitos
- Python 3.11+
- Flask
- Flask-CORS

### Instalação
```bash
# Clone o repositório
git clone <repository-url>
cd autinosis-whatsapp-bot

# Ative o ambiente virtual
source venv/bin/activate

# Instale as dependências
pip install -r requirements.txt

# Execute a aplicação
python src/main.py
```

### Configuração do Deco Chat
1. Configure o webhook do Deco Chat para apontar para: `https://seu-dominio.com/api/whatsapp/webhook`
2. Configure as credenciais de API do WhatsApp Business
3. Teste a integração usando o endpoint `/api/whatsapp/send-message`

## Uso

### Fluxo de Conversa no WhatsApp

1. **Início**: Usuário envia qualquer mensagem ou "iniciar"
2. **Seleção de Faixa Etária**: Usuário escolhe entre criança (1), adolescente (2) ou adulto (3)
3. **Localização**: Usuário informa sua cidade/estado
4. **Questionário**: Bot faz 10 perguntas, usuário responde SIM/NÃO
5. **Resultado**: Bot calcula probabilidade e recomenda especialistas
6. **Finalização**: Usuário pode fazer nova triagem ou encerrar

### Exemplo de Uso via API

```bash
# Iniciar conversa
curl -X POST http://localhost:5000/api/whatsapp/send-message \
  -H "Content-Type: application/json" \
  -d '{"phone_number": "5511999999999", "message": "iniciar"}'

# Selecionar faixa etária (criança)
curl -X POST http://localhost:5000/api/whatsapp/send-message \
  -H "Content-Type: application/json" \
  -d '{"phone_number": "5511999999999", "message": "1"}'

# Informar localização
curl -X POST http://localhost:5000/api/whatsapp/send-message \
  -H "Content-Type: application/json" \
  -d '{"phone_number": "5511999999999", "message": "São Paulo"}'

# Responder perguntas (SIM/NÃO)
curl -X POST http://localhost:5000/api/whatsapp/send-message \
  -H "Content-Type: application/json" \
  -d '{"phone_number": "5511999999999", "message": "sim"}'
```

## Modelo de Machine Learning

### Algoritmo de Cálculo
O sistema utiliza um algoritmo simplificado que:
1. Conta respostas positivas (SIM = 1, NÃO = 0)
2. Calcula porcentagem baseada nas respostas positivas
3. Aplica modificadores por faixa etária:
   - Criança: 1.1x
   - Adolescente: 1.0x
   - Adulto: 0.9x

### Perguntas por Faixa Etária

#### Criança (2-12 anos)
1. A criança faz contato visual adequado para a idade?
2. A criança responde quando chamada pelo nome?
3. A criança brinca de faz de conta ou imita ações?
4. A criança aponta para mostrar interesse em algo?
5. A criança demonstra interesse em outras crianças?
6. A criança tem comportamentos repetitivos (balançar, bater palmas)?
7. A criança tem dificuldades com mudanças na rotina?
8. A criança tem sensibilidades sensoriais (sons, texturas, luzes)?
9. A criança tem atrasos na fala ou comunicação?
10. A criança tem interesses muito específicos ou obsessivos?

#### Adolescente (13-17 anos)
1. O adolescente tem dificuldades para fazer amizades?
2. O adolescente tem dificuldades para entender sinais sociais não verbais?
3. O adolescente prefere rotinas rígidas e tem dificuldade com mudanças?
4. O adolescente tem interesses muito específicos ou intensos?
5. O adolescente tem comportamentos repetitivos ou estereotipados?
6. O adolescente tem sensibilidades sensoriais (sons, texturas, luzes)?
7. O adolescente tem dificuldades para interpretar expressões faciais?
8. O adolescente evita contato visual durante conversas?
9. O adolescente tem dificuldades para entender ironia ou sarcasmo?
10. O adolescente prefere atividades solitárias a atividades em grupo?

#### Adulto (18+ anos)
1. Você tem dificuldades para manter relacionamentos sociais?
2. Você tem dificuldades para entender sinais sociais não verbais?
3. Você prefere rotinas rígidas e tem dificuldade com mudanças imprevistas?
4. Você tem interesses muito específicos ou intensos?
5. Você tem comportamentos repetitivos ou rituais?
6. Você tem sensibilidades sensoriais (sons, texturas, luzes, cheiros)?
7. Você tem dificuldades para interpretar expressões faciais e linguagem corporal?
8. Você evita contato visual durante conversas?
9. Você tem dificuldades para entender ironia, sarcasmo ou linguagem figurada?
10. Você prefere atividades solitárias e tem dificuldade em trabalho em equipe?

## Base de Dados de Especialistas

### Regiões Cobertas
- **São Paulo/SP**: 2 neurologistas, 2 neuropsicólogos, 1 psiquiatra
- **Rio de Janeiro/RJ**: 1 neurologista, 1 neuropsicólogo, 1 psiquiatra
- **Belo Horizonte/MG**: 1 neurologista, 1 neuropsicólogo, 1 psiquiatra

### Informações dos Especialistas
- Nome completo
- Especialidade
- Endereço completo
- Telefone de contato
- Convênios aceitos
- Avaliação (1-5 estrelas)

## Considerações Importantes

### ⚠️ Avisos Legais
- Este é um sistema de **pré-diagnóstico** e **triagem**
- **NÃO substitui** consulta médica profissional
- Sempre consulte um profissional de saúde qualificado
- Os resultados são baseados em algoritmos e podem não refletir a realidade clínica

### 🔒 Privacidade e Segurança
- Dados de sessão são armazenados temporariamente
- Implementar criptografia para dados sensíveis em produção
- Conformidade com LGPD necessária para uso comercial
- Logs de auditoria recomendados

### 🚀 Melhorias Futuras
- Integração com modelo de ML mais sofisticado
- Expansão da base de especialistas
- Sistema de agendamento de consultas
- Histórico de triagens por usuário
- Dashboard administrativo
- Integração com APIs de geolocalização
- Sistema de feedback dos usuários

## Suporte e Contato

Para dúvidas técnicas ou sugestões de melhoria, entre em contato através dos canais oficiais do projeto.

---

**Desenvolvido com ❤️ para democratizar o acesso à triagem de autismo**

