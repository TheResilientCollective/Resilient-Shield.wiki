> This is only accessible if an admin has enabled workspace permissions for you

If you want to create your own model with custom data and control who has access to it, start by opening the side panel (click the hamburger menu in the top left corner of the screen).

<img width="67" height="47" alt="image" src="https://github.com/user-attachments/assets/c0ef6d0b-03c3-4288-9df4-de1503644230" />

<img width="338" height="180" alt="image" src="https://github.com/user-attachments/assets/c2d3b157-859e-4d93-aade-8c2419a4c945" />

Open the *Workspace* page.

<img width="1253" height="174" alt="image" src="https://github.com/user-attachments/assets/44997de8-a36c-4c91-b082-c71354f32bff" />

## Models
The "Models" tab is for creating new chatbots that you can talk with.

If you want to share your model with someone (or multiple people), you will need to ask an admin to create a group for you and add those people to that group. Once an admin does this, you will see an option to share your model with a particular group

## Knowledge
The "Knowledge" tab is for adding knowledge bases (RAGs) - text that your models can reference when responding to you. A model can use multiple knowledge bases, and a knowledge base can be used by multiple models.

- **Warning**: If you make a knowledge base private, admin users will still be able to see the content of your knowledge base.
- When sharing an agent with another user, you do *not* need to also share the knowledge base. The model will still be able to look up content from your knowledge base without giving the user full access to your knowledge base.

## Prompts
The "Prompts" tab is for storing the instructions given to your model. These aren't obviously seen by someone chatting with your model, though it can be accessed in the details panel. Some prompts get very complex in how they instruct a model to respond, and it can be useful to save and reuse them between models

## Tools
The "Tools" tab is for writing python functions that can interact with an API, library, or add custom behavior. It also handles secrets like API keys

# Privacy
Models, knowledge, prompts, and tools all have similar privacy settings.

<img width="946" height="191" alt="image" src="https://github.com/user-attachments/assets/8cfae56d-fb22-4e1f-9f15-5a7352e41a71" />

Generally, making something private means that only you can see/use it. 

If you want to share your model with someone (or multiple people), you will need to ask an admin to create a group for you and add those people to that group. Once an admin does this, you will see an option to share your model with a particular group.

Finally, if you want to share with everyone else on the LLM Hub, the model can be made public. You may need to ask an admin for permission to do this. Or if you are regularly publishing models, an admin can give you the ability to publish on your own.
