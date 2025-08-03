# Guia de Deploy e Hospedagem do Autinosis WhatsApp Bot

Este guia detalha onde e como você pode fazer o deploy do seu projeto Autinosis WhatsApp Bot, incluindo as etapas de configuração do GitHub e as opções de hospedagem.

## 1. Onde Fazer a Instalação (Ambientes de Execução)

As instruções de instalação que você viu (`git clone`, `pip install`, `python src/main.py`) devem ser executadas no **ambiente onde o seu bot irá rodar**. Este ambiente é um servidor ou máquina que estará sempre ligada e conectada à internet para que o bot possa receber e responder às mensagens do WhatsApp.

As opções mais comuns para este ambiente são:

*   **Servidores de Hospedagem em Nuvem (Cloud Hosting):** São a opção mais recomendada para projetos em produção, pois oferecem escalabilidade, confiabilidade e acesso 24/7. Exemplos incluem:
    *   **Heroku:** Plataforma PaaS (Platform as a Service) que simplifica o deploy de aplicações web.
    *   **Railway:** Outra plataforma PaaS popular para deploy rápido.
    *   **Render:** Similar ao Heroku e Railway, focado em facilidade de uso.
    *   **AWS (Amazon Web Services), Google Cloud Platform (GCP), Microsoft Azure:** Oferecem uma gama maior de serviços e controle, mas exigem mais conhecimento técnico.
*   **Servidor Virtual Privado (VPS):** Você aluga uma máquina virtual e tem controle total sobre ela, instalando o sistema operacional e as dependências manualmente.
*   **Máquina Local (para Testes e Desenvolvimento):** Você pode rodar o bot no seu próprio computador para desenvolvimento e testes. No entanto, ele só funcionará enquanto seu computador estiver ligado e conectado à internet, e não é adequado para uso em produção.

## 2. O Papel do GitHub

O GitHub (ou qualquer outro serviço de controle de versão como GitLab ou Bitbucket) é onde o **código-fonte do seu projeto é armazenado e gerenciado**. Ele serve como um repositório central para o seu código. As etapas são:

1.  **Desenvolvimento Local:** Você desenvolve o código no seu computador e o envia para o GitHub.
2.  **Deploy:** O servidor de hospedagem (Heroku, Railway, etc.) 


se conecta ao seu repositório no GitHub, baixa o código e o executa.

## 3. Passo a Passo para o Deploy (Exemplo com Heroku)

O Heroku é uma ótima opção para iniciantes. Aqui está um passo a passo simplificado:

### 3.1. Preparando o Projeto para o Deploy

1.  **Crie um arquivo `Procfile`:** Na raiz do seu projeto (`autinosis-whatsapp-bot/`), crie um arquivo chamado `Procfile` (sem extensão) com o seguinte conteúdo:

    ```
    web: gunicorn src.main:app
    ```

    Este arquivo diz ao Heroku como iniciar sua aplicação.

2.  **Instale o Gunicorn:** Gunicorn é um servidor WSGI para produção (mais robusto que o servidor de desenvolvimento do Flask).

    ```bash
    pip install gunicorn
    ```

3.  **Atualize o `requirements.txt`:**

    ```bash
    pip freeze > requirements.txt
    ```

4.  **Envie as alterações para o GitHub:**

    ```bash
    git add .
    git commit -m "Prepara para deploy no Heroku"
    git push origin main
    ```

### 3.2. Configurando o Heroku

1.  **Crie uma conta no Heroku:** Acesse [heroku.com](https://heroku.com) e crie uma conta gratuita.
2.  **Instale o Heroku CLI:** Siga as instruções em [devcenter.heroku.com/articles/heroku-cli](https://devcenter.heroku.com/articles/heroku-cli) para instalar a interface de linha de comando do Heroku.
3.  **Faça login no Heroku CLI:**

    ```bash
    heroku login
    ```

4.  **Crie um novo app no Heroku:**

    ```bash
    heroku create seu-nome-de-app-unico
    ```

5.  **Conecte seu app Heroku ao repositório do GitHub:**

    *   Vá para o dashboard do seu app no Heroku.
    *   Na aba "Deploy", em "Deployment method", clique em "GitHub".
    *   Conecte sua conta do GitHub e procure pelo seu repositório `autinosis-whatsapp-bot`.
    *   Clique em "Connect".

6.  **Faça o Deploy:**

    *   Na mesma aba "Deploy", você pode habilitar o "Automatic Deploys" (o deploy será feito automaticamente a cada `git push` na branch `main`) ou fazer o deploy manual clicando em "Deploy Branch".

7.  **Verifique o Deploy:**

    Após o deploy, o Heroku fornecerá uma URL pública para sua aplicação (ex: `https://seu-nome-de-app-unico.herokuapp.com`). Você pode usar essa URL para configurar o webhook no Deco Chat.

## 4. Resumo do Fluxo

1.  **Código no GitHub:** Seu código-fonte está no GitHub.
2.  **Hospedagem no Heroku (ou similar):** O Heroku baixa o código do GitHub e o executa.
3.  **Deco Chat:** Você configura o webhook do Deco Chat para apontar para a URL da sua aplicação no Heroku.
4.  **WhatsApp:** As mensagens do WhatsApp são enviadas para o Deco Chat, que as repassa para sua aplicação no Heroku. A resposta segue o caminho inverso.

## 5. Conclusão

A instalação não é feita *no* GitHub, mas sim em um **serviço de hospedagem** que *usa* o código do seu GitHub. O GitHub é o "plano" ou a "receita", enquanto o serviço de hospedagem é a "cozinha" que executa o plano para criar o prato final (seu bot em funcionamento).


