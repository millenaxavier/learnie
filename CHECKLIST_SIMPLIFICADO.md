# Checklist Simplificado: Autinosis WhatsApp Bot (Para quem não sabe programar)

Olá! Entendo que você não sabe programar e está com dificuldades. Não se preocupe, vou te dar um passo a passo bem simples e direto, focando no que você precisa fazer, sem termos técnicos complicados. Vamos lá!

--- 

## O que você já tem (e é ótimo!):

*   **O Código do Bot:** Eu já criei o código do seu bot. Ele está pronto para ser usado.
*   **Sua Conta no GitHub:** É onde vamos guardar o código do bot na internet.
*   **Sua Conta no WhatsApp Business:** É por onde o bot vai conversar com as pessoas.
*   **Sua Conta no Deco Chat:** É a ferramenta que vai fazer a ponte entre o WhatsApp e o seu bot.

--- 

## Parte 1: Colocando o Código do Bot no GitHub (Onde o Código Vive)

O GitHub é como uma "nuvem" para guardar seus arquivos de projeto. Precisamos colocar o código do bot lá.

### ✅ Passo 1: Baixe o Código do Bot para o seu Computador

*   Eu te entreguei o código do bot em uma pasta chamada `autinosis-whatsapp-bot`. Você precisa ter essa pasta no seu computador. Se não tiver, me avise para eu te ajudar a baixar.

### ✅ Passo 2: Crie um Lugar para o Código no seu GitHub

1.  Abra o site do GitHub: [github.com](https://github.com)
2.  Faça login na sua conta.
3.  No canto superior direito, clique no sinal de `+` (mais) e depois em `New repository` (Novo repositório).
4.  **Nome do Repositório:** Digite `autinosis-whatsapp-bot` (tudo junto, sem espaços).
5.  **Público ou Privado:** Escolha `Private` (Privado) para que só você veja o código.
6.  Marque a caixinha `Add a README file` (Adicionar um arquivo README).
7.  Clique no botão verde `Create repository` (Criar repositório).

### ✅ Passo 3: Coloque o Código na Pasta do GitHub no seu Computador

Esta é a parte mais importante para quem não programa. Vamos usar um programa que facilita isso:

1.  **Baixe o GitHub Desktop:** Vá em [desktop.github.com](https://desktop.github.com/) e baixe e instale esse programa no seu computador.
2.  Abra o GitHub Desktop e faça login com sua conta do GitHub.
3.  No GitHub Desktop, clique em `File` (Arquivo) > `Clone repository` (Clonar repositório).
4.  Na lista, encontre o repositório que você acabou de criar (`autinosis-whatsapp-bot`) e clique nele.
5.  Escolha uma pasta no seu computador onde o GitHub Desktop vai criar uma cópia dessa pasta (por exemplo, `Meus Documentos/Projetos/autinosis-whatsapp-bot`).
6.  Clique em `Clone`.
7.  Agora, vá até a pasta que o GitHub Desktop criou no seu computador (ex: `Meus Documentos/Projetos/autinosis-whatsapp-bot`).
8.  **Copie TUDO** que está dentro da pasta `autinosis-whatsapp-bot` que eu te dei (incluindo as pastas `src`, `venv`, e os arquivos `requirements.txt`, `README.md`, `DECO_CHAT_INTEGRATION.md`, `DEPLOYMENT_GUIDE.md`, e o `Procfile` que você vai criar no próximo passo) e **cole dentro da pasta que o GitHub Desktop criou** no seu computador. Se perguntar para substituir, diga sim.
9.  Volte para o GitHub Desktop. Ele vai mostrar que você fez mudanças.
10. Na caixa `Summary (required)` (Resumo - obrigatório) no canto inferior esquerdo, escreva: `Primeiro envio do bot`.
11. Clique no botão azul `Commit to main` (Confirmar para main).
12. Clique no botão `Push origin` (Enviar origem) no topo da tela. Isso vai enviar os arquivos para o seu GitHub na internet.

### ✅ Passo 4: Crie o Arquivo Mágico `Procfile`

Este arquivo é super importante para o bot funcionar no servidor. Ele diz ao servidor como ligar o bot.

1.  Vá na pasta principal do seu projeto no seu computador (aquela que o GitHub Desktop criou, ex: `Meus Documentos/Projetos/autinosis-whatsapp-bot`).
2.  Crie um **novo arquivo de texto** vazio dentro dessa pasta.
3.  **Nomeie o arquivo EXATAMENTE como `Procfile` (sem nenhuma extensão, nem .txt, nem .doc, nada!).** É só `Procfile`.
4.  Abra esse arquivo `Procfile` com um programa de texto simples (como Bloco de Notas no Windows, TextEdit no Mac, ou qualquer editor de código se você tiver).
5.  Cole a seguinte linha dentro dele:
    ```
    web: gunicorn src.main:app
    ```
6.  Salve o arquivo.
7.  Volte para o GitHub Desktop. Ele vai detectar que você criou o `Procfile`.
8.  Escreva um `Summary` (Resumo) como: `Adiciona Procfile`.
9.  Clique em `Commit to main` e depois em `Push origin` para enviar o `Procfile` para o GitHub.

### ✅ Passo 5: Verifique o `requirements.txt`

Este arquivo lista todas as "peças" que o bot precisa para funcionar. Eu já te dei ele pronto, mas é bom garantir que ele está lá.

1.  Na pasta principal do seu projeto no seu computador, procure pelo arquivo `requirements.txt`.
2.  Abra-o para ver se tem conteúdo dentro. Se tiver, está ok.
3.  Certifique-se de que ele foi enviado para o GitHub no Passo 3. Se não tiver certeza, volte no GitHub Desktop, veja se ele aparece nas mudanças e envie.

--- 

## Parte 2: Ligando o Bot na Internet (Hospedagem)

Agora que o código está no GitHub, precisamos de um lugar na internet para ele "viver" e funcionar 24 horas por dia. Vamos usar o **Railway** como exemplo, pois é bem fácil de usar.

### ✅ Passo 6: Crie uma Conta no Railway

1.  Acesse [railway.app](https://railway.app) e clique em `Login`.
2.  Você pode fazer login com sua conta do GitHub (é o mais fácil).

### ✅ Passo 7: Conecte o Railway ao seu GitHub e Faça o Deploy

1.  No painel do Railway, clique em `New Project` (Novo Projeto).
2.  Escolha `Deploy from GitHub repo` (Implantar do repositório GitHub).
3.  O Railway vai pedir para você autorizar o acesso ao seu GitHub. Autorize.
4.  Na lista de repositórios, encontre o seu (`autinosis-whatsapp-bot`) e clique em `Deploy Now` (Implantar Agora).
5.  O Railway vai começar a "construir" seu bot. Isso pode levar alguns minutos. Você verá uma tela com logs (textos que aparecem rapidamente). Não se preocupe se não entender, é normal.
6.  Quando terminar, você verá uma mensagem de sucesso. O Railway vai te dar um link para o seu bot. Ele será algo como `https://seu-nome-aleatorio.up.railway.app`.

### ✅ Passo 8: Copie a URL do seu Bot no Railway

*   No painel do Railway, clique no seu projeto `autinosis-whatsapp-bot`.
*   Procure por `Domains` (Domínios) ou `Public URL` (URL Pública). Copie essa URL. Ela será algo como `https://seu-nome-aleatorio.up.railway.app`. **Guarde bem essa URL!**

--- 

## Parte 3: Conectando o Deco Chat ao seu Bot (A Ponte para o WhatsApp)

Agora que seu bot está ligado na internet (no Railway), precisamos dizer ao Deco Chat onde ele deve enviar as mensagens do WhatsApp.

### ✅ Passo 9: Acesse o Painel do Deco Chat

1.  Acesse [decochat.com](https://decochat.com) e faça login na sua conta.
2.  Vá para a seção de `Integrações` ou `Webhooks` (o nome exato pode variar na interface do Deco Chat).

### ✅ Passo 10: Configure o Webhook no Deco Chat

1.  Você precisará criar um novo webhook ou editar um existente que você já tenha tentado usar.
2.  **URL do Webhook:** Aqui você vai colar a URL que você copiou do Railway (Passo 8) e **adicionar um pedacinho no final**. Ficará assim:
    *   **Sua URL do Railway:** `https://seu-nome-aleatorio.up.railway.app`
    *   **URL COMPLETA para o Deco Chat:** `https://seu-nome-aleatorio.up.railway.app/api/whatsapp/webhook`
    
    **Cole essa URL COMPLETA no campo de URL do Webhook no Deco Chat.**

3.  **Método HTTP:** Selecione `POST`.
4.  **Eventos:** Certifique-se de que o webhook está configurado para enviar `Mensagens Recebidas` (ou `message.received`, `inbound message`, etc. - o nome pode variar no Deco Chat).
5.  **Formato dos Dados:** O Deco Chat precisa enviar as mensagens para o seu bot em um formato que ele entenda. Geralmente, o Deco Chat já faz isso automaticamente. Se houver opções de formato, escolha `JSON`.
6.  **Salve** as configurações do webhook.

--- 

## Parte 4: Testando Tudo!

### ✅ Passo 11: Envie uma Mensagem para o seu Bot no WhatsApp

1.  Pegue o número do WhatsApp Business que você configurou no Deco Chat.
2.  Envie uma mensagem para esse número, por exemplo, `iniciar`.

### O que deve acontecer:

*   O WhatsApp envia a mensagem para o Deco Chat.
*   O Deco Chat, através do webhook que você configurou, envia a mensagem para o seu bot que está ligado no Railway.
*   Seu bot processa a mensagem e envia uma resposta de volta para o Deco Chat.
*   O Deco Chat, por sua vez, envia a resposta para o seu WhatsApp.

Se tudo estiver certo, você receberá a mensagem de boas-vindas do bot no seu WhatsApp:

"🤖 *Bem-vindo ao Autinosis WhatsApp Bot!*\n\nSou um assistente de triagem para autismo baseado em inteligência artificial..."

--- 

## Dicas Finais para Não Programadores:

*   **Não se preocupe com o que não entende:** Foque apenas nos passos que te dei. Você não precisa entender o que é `gunicorn` ou `webhook` a fundo, apenas que eles precisam estar configurados assim.
*   **Copiar e Colar:** Use muito o copiar e colar para as URLs e textos. Um erro de digitação pode atrapalhar tudo.
*   **Paciência:** É normal que não funcione de primeira. Revise cada passo com calma. O erro geralmente está em um detalhe.
*   **Logs do Railway:** Se não funcionar, vá no painel do seu projeto no Railway e procure por `Logs`. Lá você verá mensagens que podem indicar onde está o problema (mesmo que você não entenda tudo, pode me dizer o que aparece lá).

Você consegue! É um processo de muitos passos, mas cada um é simples. Qualquer dúvida, me diga exatamente onde você parou ou qual mensagem de erro apareceu.

