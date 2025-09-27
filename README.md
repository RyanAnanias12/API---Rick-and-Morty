"# API-rickandmorty" 

# API Rick and Morty - 

Este projeto demonstra como consumir a [Rick and Morty API](https://rickandmortyapi.com/) utilizando **Python** e a biblioteca `requests`.

## 📦 Pré-requisitos

* Python 3.x instalado
* Biblioteca `requests` instalada

Instale o `requests` com:

```bash
pip install requests
```

## 🚀 Como usar

1. Clone o repositório:

```bash
git clone https://github.com/SEU_USUARIO/API-rick-and-morty.git
cd API-rick-and-morty
```

2. Execute o script:

```bash
python main.py
```

## 📖 Código de exemplo

```python
import requests

def fetch_data(endpoint, filters={}):
    url = f"https://rickandmortyapi.com/api/{endpoint}"
    response = requests.get(url, params=filters)

    return response.json() if response.status_code == 200 else None

characters = fetch_data("character", {'name': 'Rick'})

if characters:
    print(characters)
else:
    print('Failed to fetch data')
```

## 🎯 O que o código faz?

* Define a função `fetch_data` que busca dados da API.
* No exemplo, faz uma requisição ao endpoint `character` procurando pelo personagem **Rick**.
* Exibe o JSON retornado ou uma mensagem de erro caso a requisição falhe.

## 🔗 Referências

* [Documentação oficial da API Rick and Morty](https://rickandmortyapi.com/documentation)
* [Requests – Documentação Python](https://requests.readthedocs.io/en/latest/)
# API-rickandmorty
# API---Rick-and-Morty
