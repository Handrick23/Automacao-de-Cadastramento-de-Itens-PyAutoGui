
# 📌 Automação de Cadastro de Produtos com PyAutoGUI

![Python](https://img.shields.io/badge/Python-3.13-blue?logo=python\&logoColor=white)
![PyAutoGUI](https://img.shields.io/badge/PyAutoGUI-Automation-orange)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green?logo=pandas)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen)

---

## 📖 Descrição

Este projeto foi desenvolvido em **Python** com o objetivo de **automatizar o processo de cadastro de produtos em formulários online**.
Utilizando as bibliotecas **PyAutoGUI** (para automação de cliques e teclas) e **Pandas** (para leitura e manipulação de dados), o sistema simula a interação de um usuário com o navegador, preenchendo automaticamente os campos de um site a partir de uma base de dados.

---

## ⚙️ Funcionalidades

* 🔹 Abrir o navegador automaticamente (nesse caso, Opera).
* 🔹 Acessar o site de login e inserir credenciais de forma automatizada.
* 🔹 Carregar uma base de dados (`produtos.csv`) contendo os produtos que devem ser cadastrados.
* 🔹 Preencher os formulários do sistema campo a campo, de acordo com os valores presentes na tabela.
* 🔹 Enviar cada cadastro e repetir o processo para todos os produtos da base.
* 🔹 Tratar observações opcionais (`obs`) para os produtos que possuírem esse campo.

---

## 📂 Estrutura do Projeto

```
📁 Automacao_Cadastros
 ┣ 📜 código da automação.py
 ┣ 📜 produtos.csv
 ┣ 📜 README.md
  ┣ 📜 
```

---

## 🛠️ Tecnologias Utilizadas

* **Python 3.13**
* **PyAutoGUI** → Automação de teclado, mouse e interações.
* **Time** → Controle de pausas entre as ações.
* **Pandas** → Leitura e manipulação da planilha de produtos.

---

## 📋 Pré-requisitos

Antes de rodar o projeto, é necessário instalar as dependências.
No terminal, execute:

```bash
pip install pyautogui pandas pillow
```

> ⚠️ O pacote `pillow` é necessário para algumas funções internas do PyAutoGUI.

---

## ▶️ Como Executar

1. Garanta que o arquivo **`produtos.csv`** está na mesma pasta do script.
2. Ajuste as **credenciais de login** (`email` e `senha`) diretamente no código.
3. Verifique as **posições de clique (x, y)** no código, pois podem variar de acordo com a resolução e o navegador.
4. Execute o script com:

```bash
python "código da automação.py"
```

5. O programa abrirá o navegador, acessará o site, fará login e iniciará o cadastro automático dos produtos.

---

## 📊 Estrutura esperada da base de dados (`produtos.csv`)

A planilha deve conter as seguintes colunas:

* **codigo** → Código do produto
* **marca** → Marca do produto
* **tipo** → Tipo do produto
* **categoria** → Categoria do produto
* **preco\_unitario** → Preço de venda
* **custo** → Custo do produto
* **obs** → Observações adicionais (opcional)

Exemplo:

```csv
codigo,marca,tipo,categoria,preco_unitario,custo,obs
1234,Nike,Tênis,Esportivo,299.90,150.00,Promoção de lançamento
5678,Adidas,Camiseta,Vestuário,99.90,40.00,
```

---

## ⚠️ Observações Importantes

* O projeto **simula ações humanas**, portanto, qualquer mudança no layout do site pode exigir ajustes no código (coordenadas de cliques, número de TABs, etc.).
* Recomenda-se **não usar o computador** durante a execução da automação, para não interferir nos comandos.
* Sempre **teste com poucos registros** antes de rodar em massa, para evitar cadastros duplicados ou incorretos.

---

## 🚀 Possíveis Melhorias Futuras

* Captura automática das coordenadas dos campos.
* Implementação de tratamento de exceções (caso o site demore a carregar).
* Interface gráfica para selecionar o arquivo CSV e as credenciais.
* Exportação de um relatório final dos produtos cadastrados com sucesso.

---
