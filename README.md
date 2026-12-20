# AI Chatbot for WhatsApp with EvolutionAPI

This project is a WhatsApp chatbot that uses:

- [EvolutionAPI](https://doc.evolution-api.com/v2/pt/get-started/introduction) for integration with WhatsApp
- [FastAPI](https://fastapi.tiangolo.com/) to the API
- [LangChain](https://www.langchain.com/) for managing the conversation with AI
- Models of [OpenAI](https://platform.openai.com/)
- Docker and Docker Compose to simplify deployment

---

## How to set up the project

1. **Clone the repository:**

```bash
git clone https://github.com/gustavokoehlerdev/whatsapp_ai_bot.git
cd whatsapp_ai_bot
```

2. **Create your `.env` file from the `.env.example` file**

Copy the example file and edit it with your keys:

```bash
cp .env.example .env
```

Edit the `.env` file and add the following values:

- `OPENAI_API_KEY` (your OpenAI key)
- `AUTHENTICATION_API_KEY` (EvolutionAPI authentication key)
- `EVOLUTION_INSTANCE_NAME` (name of the instance in EvolutionAPI)

⚠️ The value of `EVOLUTION_INSTANCE_NAME` must be exactly the same as the name of the instance that will be created in the EvolutionAPI dashboard at:

[http://localhost:8080/manager](http://localhost:8080/manager)

Through this panel, you can add and connect a new WhatsApp instance and assign it a name.

3. **Add documents for RAG (Document Retrieval):**

Place the documents you wish to use for RAG (Retrieval-Augmented Generation) searches into the following folder:

```
rag_files/
```

Files in this folder will be automatically vectorized and used for AI-generated responses.

4. **Adjust the prompts in the `.env` file:**

Before launching the containers, customize the following prompts to suit your application's context:

- `AI_CONTEXTUALIZE_PROMPT` (a prompt used to generate context based on user messages)
- `AI_SYSTEM_PROMPT` (a prompt that defines the assistant's behavior and role)

These variables are essential for ensuring the chatbot responds appropriately to your specific use case.

⚠️ This step must be completed **before** launching the containers.

5. **Upload containers with Docker Compose:**

```bash
docker-compose up --build
```

6. **Access the EvolutionAPI dashboard:**

The EvolutionAPI dashboard will be available at: [http://localhost:8080/manager](http://localhost:8080/manager)

Use the dashboard to add and manage your instances.

7. **Connect your WhatsApp instance and configure the webhook:**

Once your instance is connected to WhatsApp, go to the instance settings in the EvolutionAPI dashboard and:

- Add the following webhook:

```
http://bot:8000/webhook
```

- Enable the `MESSAGES_UPSERT` event.

---

### Questions or suggestions for improvement?
Feel free to open issues or contribute to the project.
