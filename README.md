# 🐍 Alura Python

Projetos desenvolvidos durante meus estudos de Python na [Alura](https://www.alura.com.br/). O tema é o **Sabor Express**, que evolui de uma aplicação de terminal para a orientação a objetos e o consumo e a criação de APIs.

## 📚 Projetos

| Pasta | O que é | Principais conceitos |
|---|---|---|
| [`sabor-express`](./sabor-express) | Aplicação de terminal para cadastrar, listar e ativar/desativar restaurantes, além de exercícios de prática | Funções, listas, dicionários, condicionais, laços e tratamento de exceções |
| [`oo - sabor express`](./oo%20-%20sabor%20express) | Modelagem de restaurantes, avaliações e cardápio | Classes, herança, classes abstratas, polimorfismo e propriedades |
| [`oo-sabor-express-pt2`](./oo-sabor-express-pt2) | Consumo de uma API de restaurantes, geração de arquivos JSON e API própria | `requests`, JSON e FastAPI |

Cada pasta tem seu próprio README com mais detalhes.

## 🚀 Como executar

**Pré-requisito:** Python 3.12 ou superior.

```bash
git clone https://github.com/Ericao327/Alura-Pyhton.git
cd Alura-Pyhton
```

### Sabor Express (terminal)

```bash
cd sabor-express
python3 app.py
```

> O programa usa `os.system('clear')`, disponível em Linux e macOS. No Windows, troque `'clear'` por `'cls'`.

### Sabor Express com orientação a objetos

```bash
cd "oo - sabor express"
python3 app.py
```

### Sabor Express com API

```bash
cd oo-sabor-express-pt2
python3 -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt

python app.py                 # gera os cardápios em JSON
uvicorn main:app --reload     # inicia a API
```

A documentação interativa da API fica em `http://127.0.0.1:8000/docs`.

Os comandos `cd` de cada projeto partem da raiz do repositório.
