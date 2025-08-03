# Checklist de Integração: Autinosis WhatsApp Bot (Deco Chat & GitHub)

Este checklist foi criado para você, que é totalmente leiga, com passos bem específicos sobre o que fazer no GitHub, na hospedagem do seu bot e no Deco Chat. Siga cada passo com atenção!

## Parte 1: Preparando seu Código no GitHub (e para o Deploy)

Esta parte garante que seu código esteja pronto para ser enviado para um servidor e para o Deco Chat se comunicar com ele.

### ✅ Passo 1: Tenha o Código do Bot no seu Computador

*   Você já tem o código do Autinosis WhatsApp Bot que eu te forneci. Ele está na pasta `/home/ubuntu/autinosis-whatsapp-bot` no ambiente onde eu trabalhei. Você precisará ter acesso a essa pasta no seu computador.

### ✅ Passo 2: Crie um Repositório no GitHub

1.  Acesse [github.com](https://github.com) e faça login na sua conta (ou crie uma, se ainda não tiver).
2.  No canto superior direito, clique no sinal de `+` e selecione `New repository` (Novo repositório).
3.  **Repository name (Nome do repositório):** Dê um nome para o seu projeto, por exemplo, `autinosis-whatsapp-bot`.
4.  **Description (Descrição):** (Opcional) Escreva uma breve descrição, como "Bot de WhatsApp para triagem de autismo com IA".
5.  **Public ou Private (Público ou Privado):** Escolha `Private` (Privado) para manter seu código seguro.
6.  **Add a README file (Adicionar um arquivo README):** Marque esta opção.
7.  Clique em `Create repository` (Criar repositório).

### ✅ Passo 3: Envie o Código para o seu Repositório no GitHub

Agora você precisa copiar os arquivos da pasta do bot do seu computador para o GitHub. Existem duas formas principais:

#### Opção A: Usando o GitHub Desktop (Recomendado para Leigos)

1.  Baixe e instale o [GitHub Desktop](https://desktop.github.com/).
2.  Abra o GitHub Desktop e faça login com sua conta do GitHub.
3.  Clique em `File` (Arquivo) > `Clone repository` (Clonar repositório).
4.  Na aba `GitHub.com`, selecione o repositório que você acabou de criar (`autinosis-whatsapp-bot`).
5.  Escolha uma pasta no seu computador onde o repositório será clonado (por exemplo, `C:\Projetos\autinosis-whatsapp-bot`).
6.  Clique em `Clone`.
7.  Agora, copie **todos os arquivos e pastas** que eu te forneci (da pasta `autinosis-whatsapp-bot`, incluindo `src`, `venv`, `requirements.txt`, `README.md`, `DECO_CHAT_INTEGRATION.md`, `DEPLOYMENT_GUIDE.md`, e o `Procfile` que você vai criar no próximo passo) para dentro da pasta que o GitHub Desktop criou no seu computador (ex: `C:\Projetos\autinosis-whatsapp-bot`).
8.  Volte para o GitHub Desktop. Ele deve detectar as mudanças.
9.  No canto inferior esquerdo, em `Summary (required)` (Resumo - obrigatório), escreva uma mensagem curta, como "Primeiro envio do código do bot".
10. Clique em `Commit to main` (Confirmar para main).
11. Clique em `Push origin` (Enviar origem) no topo da tela para enviar os arquivos para o GitHub.

#### Opção B: Usando a Linha de Comando (Mais Avançado)

1.  Abra o terminal (ou Prompt de Comando no Windows, Terminal no macOS/Linux).
2.  Navegue até a pasta onde está o código do seu bot no seu computador:
    ```bash
    cd /caminho/para/sua/pasta/autinosis-whatsapp-bot
    ```
3.  Inicialize um repositório Git local:
    ```bash
    git init
    ```
4.  Adicione o repositório remoto do GitHub (substitua `SEU_USUARIO` e `SEU_REPOSITORIO` pelos seus dados):
    ```bash
    git remote add origin https://github.com/SEU_USUARIO/SEU_REPOSITORIO.git
    ```
5.  Adicione todos os arquivos ao stage:
    ```bash
    git add .
    ```
6.  Faça o primeiro commit:
    ```bash
    git commit -m "Primeiro envio do código do bot"
    ```
7.  Envie para o GitHub:
    ```bash
    git branch -M main
    git push -u origin main
    ```

### ✅ Passo 4: Crie o Arquivo `Procfile` (Muito Importante para Hospedagem!)

Este arquivo diz ao servidor de hospedagem como iniciar sua aplicação.

1.  Na pasta principal do seu projeto (`autinosis-whatsapp-bot`), crie um novo arquivo de texto.
2.  **Nomeie o arquivo exatamente como `Procfile` (sem nenhuma extensão, nem .txt!).** Preste muita atenção a isso.
3.  Abra o `Procfile` com um editor de texto simples (Bloco de Notas, VS Code, Sublime Text, etc.).
4.  Cole a seguinte linha dentro dele:
    ```
    web: gunicorn src.main:app
    ```
5.  Salve o arquivo.
6.  **Envie o `Procfile` para o GitHub:** Se você usou o GitHub Desktop, ele detectará a mudança. Se usou a linha de comando, execute:
    ```bash
    git add Procfile
    git commit -m "Adiciona Procfile para deploy"
    git push origin main
    ```

### ✅ Passo 5: Atualize o `requirements.txt`

Este arquivo lista todas as bibliotecas que seu bot precisa para funcionar. Eu já fiz isso para você, mas é bom saber como fazer caso você adicione mais coisas no futuro.

1.  Abra o terminal (ou Prompt de Comando) na pasta do seu projeto (`autinosis-whatsapp-bot`).
2.  Ative o ambiente virtual (se você estiver testando localmente):
    ```bash
    source venv/bin/activate  # No Linux/macOS
    # ou
    venv\Scripts\activate     # No Windows
    ```
3.  Execute o comando para gerar o `requirements.txt` atualizado:
    ```bash
    pip freeze > requirements.txt
    ```
4.  **Envie o `requirements.txt` para o GitHub:** Se houver mudanças, envie-as para o GitHub como no Passo 3.

## Parte 2: Hospedando seu Bot (Deploy)

Esta parte é onde seu bot ganha vida na internet. Vou focar no Heroku como exemplo, pois é amigável para iniciantes.

### ✅ Passo 6: Crie uma Conta no Heroku

1.  Acesse [heroku.com](https://heroku.com) e clique em `Sign up` (Cadastrar).
2.  Preencha seus dados e siga as instruções para criar e verificar sua conta.

### ✅ Passo 7: Conecte o Heroku ao seu GitHub

1.  Após fazer login no Heroku, vá para o seu Dashboard (Painel de Controle).
2.  Clique em `New` (Novo) no canto superior direito e selecione `Create new app` (Criar novo aplicativo).
3.  Dê um nome único para o seu aplicativo (ex: `autinosis-bot-seu-nome`).
4.  Clique em `Create app`.
5.  Na página do seu novo aplicativo, vá para a aba `Deploy` (Implantação).
6.  Em `Deployment method` (Método de implantação), selecione `GitHub`.
7.  Clique em `Connect to GitHub` (Conectar ao GitHub) e siga as instruções para autorizar o Heroku a acessar seus repositórios.
8.  Na caixa de busca, digite o nome do seu repositório (`autinosis-whatsapp-bot`) e clique em `Connect` (Conectar).

### ✅ Passo 8: Faça o Deploy do seu Bot

1.  Na mesma aba `Deploy` no Heroku, você verá a seção `Manual deploy` (Implantação manual).
2.  Certifique-se de que a branch selecionada é `main`.
3.  Clique em `Deploy Branch` (Implantar Branch).
4.  O Heroku começará a construir e implantar seu aplicativo. Isso pode levar alguns minutos. Você verá os logs de construção na tela.
5.  Quando terminar, você verá a mensagem "Your app was successfully deployed." (Seu aplicativo foi implantado com sucesso.)
6.  Clique em `View app` (Ver aplicativo) para abrir a URL do seu bot. Você provavelmente verá uma mensagem de erro no navegador, o que é normal, pois ele é uma API e não um site visual. O importante é que ele esteja rodando.

### ✅ Passo 9: Copie a URL do seu Bot no Heroku

*   A URL do seu bot será algo como `https://seu-nome-de-app-unico.herokuapp.com`. Copie esta URL, pois você precisará dela para configurar o Deco Chat.

## Parte 3: Configurando o Deco Chat

Esta parte conecta o WhatsApp (via Deco Chat) ao seu bot que está rodando no servidor.

### ✅ Passo 10: Acesse o Painel do Deco Chat

1.  Acesse [decochat.com](https://decochat.com) e faça login na sua conta.
2.  Vá para a seção de `Integrações` ou `Webhooks` (o nome pode variar dependendo da interface do Deco Chat).

### ✅ Passo 11: Configure o Webhook

1.  Você precisará criar um novo webhook ou editar um existente.
2.  **URL do Webhook:** Cole a URL do seu bot que você copiou do Heroku (ex: `https://seu-nome-de-app-unico.herokuapp.com`).
3.  **Caminho do Webhook:** Adicione `/api/whatsapp/webhook` ao final da URL. Então, a URL completa ficará assim:
    `https://seu-nome-de-app-unico.herokuapp.com/api/whatsapp/webhook`
4.  **Método HTTP:** Selecione `POST`.
5.  **Eventos:** Certifique-se de que o webhook está configurado para enviar mensagens recebidas (geralmente `message.received` ou similar).
6.  **Formato dos Dados:** O Deco Chat deve enviar os dados da mensagem no formato JSON. O bot espera algo como:
    ```json
    {
      "from": "5511999999999",
      "text": "mensagem do usuário",
      "timestamp": "2025-08-03T10:00:00Z",
      "message_id": "unique_message_id"
    }
    ```
    Verifique se o Deco Chat permite configurar o formato de saída ou se ele já envia nesse padrão.
7.  **Salve** as configurações do webhook.

### ✅ Passo 12: Teste a Integração

1.  Envie uma mensagem para o número do WhatsApp configurado no Deco Chat (por exemplo, "iniciar").
2.  O Deco Chat deve receber a mensagem e enviá-la para o seu bot via o webhook que você configurou.
3.  Seu bot no Heroku deve processar a mensagem e enviar uma resposta de volta para o Deco Chat.
4.  O Deco Chat, por sua vez, enviará a resposta para o seu WhatsApp.

Se tudo estiver configurado corretamente, você receberá a mensagem de boas-vindas do bot no seu WhatsApp:

"🤖 *Bem-vindo ao Autinosis WhatsApp Bot!*\n\nSou um assistente de triagem para autismo baseado em inteligência artificial..."

## Dicas Importantes para Leigos

*   **Paciência:** Configurar isso pela primeira vez pode levar tempo e exigir algumas tentativas e erros. Não desanime!
*   **Logs:** Se algo não funcionar, verifique os logs do seu aplicativo no Heroku (na aba `More` > `View logs` no dashboard do app). Eles mostrarão erros que podem te ajudar a identificar o problema.
*   **Documentação:** Consulte a documentação oficial do Heroku e do Deco Chat para detalhes específicos de cada plataforma.
*   **Comunidade:** Se tiver dificuldades, procure comunidades online (fóruns, grupos) sobre Flask, Heroku ou Deco Chat. Muitas pessoas já passaram por isso e podem ajudar.

Boa sorte com seu projeto!

