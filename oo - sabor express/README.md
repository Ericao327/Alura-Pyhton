# 🍽️ Sabor Express — Orientação a Objetos em Python

Projeto de estudo do curso de Python da [Alura](https://www.alura.com.br/), com foco em **Programação Orientada a Objetos**. A aplicação modela restaurantes, avaliações de clientes e itens de cardápio.

## 📋 Funcionalidades

- Cadastro de restaurantes com nome e categoria
- Alternância do estado do restaurante (ativo/inativo)
- Recebimento de avaliações (notas maiores que 0 e até 5) e cálculo da média
- Cardápio com pratos, bebidas e sobremesas
- Desconto específico para cada tipo de item
- Listagem de restaurantes e exibição do cardápio no terminal

## 🧠 Conceitos praticados

| Conceito | Onde aparece |
|---|---|
| Classes e objetos | `Restaurante`, `Avaliacao` |
| Herança | `Prato`, `Bebida` e `Sobremesa` herdam de `ItemCardapio` |
| Classe abstrata | `ItemCardapio` (módulo `abc`) |
| Polimorfismo | Cada item implementa seu próprio `aplicar_desconto()` |
| Propriedades | `@property` em `ativo`, `media_avaliacoes` e `exibir_cardapio` |
| Método de classe | `@classmethod` em `listar_restaurantes()` |
| Composição | `Restaurante` reúne avaliações e itens do cardápio |

## 🗂️ Estrutura do projeto

```
oo - sabor express/
├── app.py                    # Ponto de entrada
└── Modelos/
    ├── restaurante.py
    ├── avaliacao.py
    └── cardapio/
        ├── item_cardapio.py  # Classe base abstrata
        ├── prato.py
        ├── bebida.py
        └── sobremesa.py
```

## 💰 Descontos

| Item | Desconto |
|---|---|
| Prato | 5% |
| Bebida | 8% |
| Sobremesa | 15% |

## 🚀 Como executar

**Pré-requisito:** Python 3.12 ou superior. Não há dependências externas.

```bash
git clone https://github.com/Ericao327/Alura-Pyhton.git
cd "Alura-Pyhton/oo - sabor express"
python3 app.py
```

## 🖥️ Exemplo de saída

```
Cardapio do restaurante Praça

1. Nome: Suco de Melancia | Preço - R$ 4.60 | Tamanho: grande
2. Nome: Paozinho | Preço - R$ 1.90 | Descrição: O melhor pão da cidade
```
