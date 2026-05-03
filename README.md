# Automação de Cadastro de Produtos

Projeto em Python para automatizar o cadastro de produtos em uma página web, usando PyAutoGUI para preencher os campos automaticamente e pandas para ler a base de dados em CSV.

## O que o projeto faz

Esse projeto abre o site, faz o login, importa a lista de produtos e cadastra cada item automaticamente.

Fluxo do projeto:

- abrir o navegador
- entrar no site
- preencher login e senha
- ler a tabela de produtos
- cadastrar os produtos um por um

## Arquivos do projeto

- `main.py`: arquivo principal da automação
- `capturar_posicao_mouse.py`: usado para descobrir as coordenadas do mouse
- `produtos.csv`: base de dados usada no cadastro

## Tecnologias usadas

- Python
- PyAutoGUI
- pandas

## Como executar

Primeiro, instale as bibliotecas:

```bash
pip install -r requirements.txt
```

Depois, rode o arquivo principal:

```bash
python main.py
```

Se precisar descobrir as posições do mouse na tela:

```bash
python capturar_posicao_mouse.py
```

## Observações

- O projeto foi feito para estudo e prática de automação.
- As coordenadas dos cliques podem mudar dependendo da tela.
- Credenciais reais não devem ser publicadas no GitHub.
- O ideal é usar variáveis de ambiente ou um arquivo `.env` não versionado para login e senha.

## Possíveis melhorias

- usar variáveis de ambiente para login e senha
- tratar possíveis erros durante a execução
- validar os dados antes do cadastro
- usar reconhecimento de imagem em vez de coordenadas fixas

## Autora

Brunna Leite Felix
