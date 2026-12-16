Projeto de estudos em Python, desenvolvido em um curso da [Alura](https://www.alura.com.br/). Ele consome uma API pública de restaurantes, separa os cardápios em arquivos JSON e disponibiliza os dados por meio de uma API própria feita com FastAPI.

## 📚 Conceitos praticados

| Conceito | Onde aparece |
| --- | --- |
| Requisições HTTP com `requests` | `app.py` e `main.py` |
| Verificação do status code | `app.py` e `main.py` |
| Agrupamento de dados com dicionários e listas | `app.py` |
| Gravação de arquivos JSON | `app.py` |
| Rotas com FastAPI | `main.py` |
| Parâmetros de consulta (query parameters) | `main.py` |

## 📁 Estrutura do projeto

```
oo-sabor-express-pt2/
├── app.py              # Consome a API e gera um JSON por restaurante
├── main.py             # API com FastAPI
├── requirements.txt    # Dependências
├── .gitignore
├── Burger King.json
├── KFC.json
├── McDonald’s.json
├── Pizza Hut.json
├── Taco Bell.json
└── Wendy’s.json
```

## 🚀 Como executar

1. Clone o repositório e entre na pasta do projeto:

```bash
git clone https://github.com/Ericao327/Alura-Pyhton.git
cd Alura-Pyhton/oo-sabor-express-pt2
```

2. Crie e ative um ambiente virtual:

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Linux/macOS
source venv/bin/activate
```

3. Instale as dependências:

```bash
pip install -r requirements.txt
```

### Gerar os cardápios em JSON

```bash
python app.py
```

O script busca os dados em [restaurantes.json](https://guilhermeonrails.github.io/api-restaurantes/restaurantes.json) e grava um arquivo para cada restaurante.

### Iniciar a API

```bash
uvicorn main:app --reload
```

A API fica disponível em `http://127.0.0.1:8000`, e a documentação interativa em `http://127.0.0.1:8000/docs`.

## 🔌 Endpoints

| Método | Rota | Descrição |
| --- | --- | --- |
| GET | `/api/hello` | Retorna uma mensagem de teste |
| GET | `/api/restaurantes/?restaurante=<nome>` | Retorna o cardápio do restaurante informado |

Exemplo:

```bash
curl "http://127.0.0.1:8000/api/restaurantes/?restaurante=Burger%20King"
```

Formato da resposta (resumido):

```json
{
  "Restaurante": "Burger King",
  "Cardapio": [
    {
      "item": "Whopper® Sandwich",
      "price": 46.35,
      "description": "Uma opção saudável e equilibrada."
    }
  ]
}
```

O nome deve ser igual ao que vem da API de origem. `McDonald’s` e `Wendy’s` usam o apóstrofo tipográfico (`’`), e não o simples (`'`).

## 👨‍💻 Autor

[Ericao327](https://github.com/Ericao327)
