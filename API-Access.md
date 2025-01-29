If you need API access, we use api key based authentication. Your api key can be generated in Settings > Account > API Keys 

<img width="894" alt="image" src="https://github.com/user-attachments/assets/86069f9d-e9f7-495c-9f7a-33735fcda1ab" />

Once generated, add your the key like `sk-xxxxxxxxxxxxx` to your code. Here's example python and curl usage:

``` bash
curl -X POST \
  'https://<main url>/api/chat/completions' \
  -H 'Authorization: Bearer sk-xxxxxxxxxxxxxxxxxxx' \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "llama3.1:latest",
    "messages": [
      {"role": "system", "content": "You are a helpful assistant"},
      {"role": "user", "content": "why is the sky blue"}
    ]
  }'
```

``` python
import requests

def askOllama(userPrompt):
    headers = {
        "Authorization": "Bearer sk-xxxxxxxxxxxxxxxxxxx", # insert your key here
        "Content-Type": "application/json"
    }

    data = {
        "model": "llama3.1:latest",
        "messages": [
            {"role": "system", "content": "You are a helpful assistant"},
            {"role": "user", "content": userPrompt}
        ]
    }

    # URL of the API endpoint
    url = "https://<main url>/api/chat/completions" # insert in the url to the portal ending in .com/api/chat/completions

    response = requests.post(url, headers=headers, json=data)
    response_json = response.json()
    # Access the content in the 'choices' field
    content = response_json['choices'][0]['message']['content']
    # Print the content
    print(content)
    return content
    
askOllama("why is the sky blue")
```

If you're using someone else's service, the process will be slightly different for each service, but it might look something like the following:

<img width="697" alt="image" src="https://github.com/user-attachments/assets/f794a58b-0be1-47f5-a423-255b61085733" />
