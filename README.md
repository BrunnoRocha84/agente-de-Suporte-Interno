# Projeto: Agente de Suporte (n8n + LangChain)

Este repositório contém os fluxos n8n para um Agente de IA (chatbot) de suporte ao time de Operações, construído com LangChain.

O objetivo principal deste **Agente** é consultar uma base de conhecimento (ex: Procedimentos Operacionais Padrão) e fornecer respostas precisas e contextualizadas para a equipe, diretamente através do Google Chat.

##  workflows Inclusos

Este projeto é dividido em dois fluxos principais para melhor organização e escalabilidade:

### 1. `agente_principal.json`

Este é o "cérebro" do projeto. Suas responsabilidades são:

* **Receber a Mensagem:** Inicia através de um Webhook (para o Google Chat).
* **Processar a Entrada:** Identifica o usuário e a mensagem.
* **Orquestrar o Agente:** Utiliza o nó do Agente LangChain para:
    * Manter a **Memória** da conversa (via Postgres).
    * Usar a ferramenta **vectorStore** (RAG) para buscar informações na base de conhecimento (Supabase).
    * Utilizar ferramentas auxiliares como `think` (para raciocínio) e `saveUnansweredQuestion` (para registrar falhas).
* **Chamar o Despachador:** Ao final, ele passa a resposta JSON formatada para o fluxo `despachador_google_chat.json`.

### 2. `despachador_google_chat.json`

Este fluxo é o "mensageiro". Sua única responsabilidade é receber a resposta pronta do agente e entregá-la ao usuário.

* **Receber a Resposta:** Inicia por um `Execute Workflow Trigger`.
* **Formatar a Saída:** Faz o "parse" do JSON, divide a resposta em múltiplas mensagens (se necessário) e aplica pausas (`Wait`) para uma experiência de usuário mais natural.
* **Enviar ao Google Chat:** Envia a(s) mensagem(ns) formatada(s) para a sala de chat correta.

## 🚀 Escalabilidade e Novas Funcionalidades

A arquitetura deste projeto foi pensada para ser **altamente escalável**. A separação entre o "Agente" (cérebro) e o "Despachador" (mensageiro) permite:

* **Adicionar Novas Ferramentas:** Você pode facilmente adicionar novas funcionalidades ao **Agente** (como conectar-se a outras APIs, bancos de dados ou ferramentas de sistema) no fluxo `agente_principal.json` sem precisar alterar a lógica de entrega de mensagens.
* **Novos Canais:** Se, no futuro, a **Organização** quiser que este **Agente** responda também no Slack ou Microsoft Teams, basta criar um novo fluxo "despachador" (`despachador_slack.json`, por exemplo) e fazer o agente principal chamá-lo.

## 🛠️ Como Utilizar

1.  **Clone o Repositório:**
    ```bash
    git clone [URL_DO_SEU_REPOSITORIO]
    ```
2.  **Importe no n8n:** Importe os dois arquivos `.json` para sua instância do n8n.
3.  **Configure as Credenciais:** Certifique-se de que todas as credenciais (Supabase, OpenAI, Google Chat, Cohere, etc.) estão configuradas e ativas no n8n.
4.  **Ative os Fluxos:** Ative ambos os fluxos (`agente_principal.json` e `despachador_google_chat.json`).
5.  **Configure o Webhook:** Configure o Google Chat para enviar mensagens para o URL do Webhook de produção do fluxo `agente_principal.json`.