Welcome to the Openmind-bild wiki!
import requests

url = "https://api.openmind.org/v1/chat"
headers = {"Authorization": "Bearer om1_live_xxxxx"}  # apni key
data = {"model": "om1-large", "messages": [{"role": "user", "content": "Hello!"}]}

r = requests.post(url, headers=headers, json=data)
print(r.json())