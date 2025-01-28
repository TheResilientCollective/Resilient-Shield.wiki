
<div align="center">
<img src="https://github.com/user-attachments/assets/92b19e2e-0951-4636-a67e-ae7d9c05f9a4" alt="Main logo is a circular logo with California, and San Diego highlighted in the center. This is surrounded by different microbes." />
</div>

The LLM hub is a collection of Large Language Models like ChatGPT with varying levels of security, so you can ask questions and query sensitive data that you typically can't safely ask ChatGPT.

## Getting Started with the LLM Hub

To get access, post a message in the [#llm-hub](https://theresilient.slack.com/archives/C08BD5FPE4Q) Slack channel with your name and email[\[1\]](#Footnotes). Someone will follow up with a private message giving you temporary login credentials and a link to the portal.

![Landing page after login, shows a sidebar without any chat history, and the main center of the page is a chat messaging system with mistral:latest as the active model](https://github.com/user-attachments/assets/3f10748e-ed3f-4c0b-a84d-b4ebb03c0fd4)

Once logged in you can simply start chatting with the chatbot. There are additionally a few sample conversation starters to show you what the model can do. 

The following sections assume you are comfortable with some jargon. You can get digestible definitions here: [[Jargon]]

---

## Using different models
The LLM hub allows you to talk with several different LLM models. Different models are better and worse at various tasks. Some are better at math, some are better at conversations, some are better at reasoning, some are better at looking through large amounts of data, some respond extremely quickly. Depending on your topic, you may get better behavior out of different models.


Model | What it's good at | What it's bad at
-- | -- | --
Llama3.1 | chat, general knowledge | parsing data, math
Gemini 1.5 Pro | chat, general knowledge, domain specific knowledge, math | parsing data
Gemini 2.0 Flash | quick responses, chat |  
Mistral | parsing data, chat, general knowledge | domain specific knowledge, reasoning, math

In the top left of your chat window, you can select which model you want to use.

![dropdown of different models that can be selected from the button in the top left of the chat window](https://github.com/user-attachments/assets/778dd0ce-a34b-4430-a0ba-1c4d21a00920)

You can jump between models by clicking on the model name. The new model will have access to anything you said in your current conversation.

You can start a new conversation by clicking the "New Chat" button in the top left.

![new chat button in the top left of the browser window](https://github.com/user-attachments/assets/6eb4daa8-2cc5-44ba-a54b-4ad28a40ad7b)

If you want to experiment with different models and compare the results (to see if the models are good at certain tasks), there is a small '+' button next to the model name in the top left of the chat window. Once clicked, you can choose each of the models you want to use. Typing something in the chatbox will send the message to both models and their responses will appear side by side in the chat window

![side by side responses of mistral and google gemini](https://github.com/user-attachments/assets/1e5550ba-0b42-4e48-987c-b78525e7dfbe)


## Security - What can I talk about?

Some models are hosted by the [[San Diego Super Computing Center]] and some are hosted by various companies in the cloud. The company controlled models may be collecting data on your conversations and *should not be used for sensitive data*. These models are all marked `NOT SECURE`.

Models that are marked `SAFE FOR SENSITIVE DATA` (or `SECURE`) are hosted by the [[San Diego Super Computing Center]] and can be used for sensitive data. This means you can enter HIPPA protected data, other PII data, data that might be protected by an NDA or other agreement. We control access to the data in the San Diego Super Computing Center and are *not* collecting information about your conversations. You are the only one who sees your conversations. 


## Connecting data

You can use the LLM hub for sorting through data and having the model extract information from it. You can use it to perform some calculations or other synthesis activities. In order to add your data, you can drag and drop your files into the chat. Not all files will work well depending on the use case. If you are trying to get a model to parse data from a table, make sure the data is in an actual table and not just an image or a grpah. Current models (as of early 2025) cannot reliably extract data from graphs. The more extraneous information in the file, the more likely the model is to get confused, so try to limit the file data to only what you need.

The `llama3.1:latest` model already has some sample data loaded into it. Data includes high level hospitalization, death, and norovirus rates in San Diego. Current work is being done to more easily and dynamicaly connect models to data sources.

You are responsible for where you send your data. Make note of whether the model you are using is `SECURE` or `NOT SECURE`. If your data is private, only use `SECURE` models.


---

### Footnotes

[\[1\]](#getting-started-with-the-llm-hub): Because this is public, and there's so much hype around AI, we get a lot of unauthorized attempts to create accounts. In response, we've made it so that random people can't request new accounts. A consequence of that is a less easy sign-up process.

