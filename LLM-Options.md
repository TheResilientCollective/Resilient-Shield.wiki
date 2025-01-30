In the top right of your chat with an LLM, there's a button to set the controls for your chat
<img width="39" alt="image" src="https://github.com/user-attachments/assets/4ee62f0d-2879-49de-9b01-dd327ef95032" />


<img width="1510" alt="image" src="https://github.com/user-attachments/assets/2bda78d7-9a77-4cba-a9b6-504b0f0b0409" />

## System Prompt
The system prompt is a way of telling the LLM how you want it to respond to every message you send it. You might, for instance, like your information laid out in tables. You can specify a system prompt like:
> You are a helpful assistant that collects information in response to questions. Always respond with information in a markdown table

Now, when you ask a question like
> What is the best ice cream flavor?

You will get a response in a table:
<img width="1031" alt="image" src="https://github.com/user-attachments/assets/aac3e762-928d-44e0-92b8-ff7e1978578b" />

Prompts are a very powerful and flexible way of getting an LLM to do what you want it to do. Here is a resource with a bunch of sample prompts for different tasks: [LLM Prompt Library](https://github.com/abilzerian/LLM-Prompt-Library?tab=readme-ov-file).

## Temperature
<img width="363" alt="image" src="https://github.com/user-attachments/assets/04971e45-dec8-4930-a3d5-3fca0cd52f53" />

Temperature can roughly be equated to the *creativity* of the response from an LLM. The higher the temperature, the more creative the response. A temperature of 0 will produce the exact same result every time in response to a message. A temperature of 1 will produce very different results each time.

Unfortunately, in the interface, temperature currently only allows you to set between 0 and 1. The API does not have this restriction.