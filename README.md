from openai import OpenAI
import json

api_key = "xxxxxxxxxxx"
base_url = "xxxxxxxxxx"
path = "xxxxxxxxx"
question = "你好"

client = OpenAI(
    api_key=api_key,
    base_url=base_url,
)

completion = client.chat.completions.create(model=path, messages=[{'role': 'user', 'content': question}])
response = json.loads(completion.model_dump_json())
print(completion.model_dump_json())
print(response['choices'][0]['message']['content'])
