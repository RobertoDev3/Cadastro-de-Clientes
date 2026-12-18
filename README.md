# Cadastro de Clientes

[![Layout do Cadastro de Clientes](assets/layout.JPG)](https://robertodev3.github.io/Cadastro-de-Clientes)

[![Ver o site no ar](https://img.shields.io/badge/ver_o_site_no_ar-robertodev3.github.io-222222?style=for-the-badge&logo=github&logoColor=white)](https://robertodev3.github.io/Cadastro-de-Clientes)

Um CRUD de clientes que fiz em 2023 para treinar JavaScript e consumo de API. Os dados ficam salvos no `localStorage` do navegador, então não há servidor nem banco.

## O que faz

- **Cadastrar, editar e excluir.** O formulário abre num modal; a exclusão pede confirmação antes de apagar.
- **Estados e cidades do IBGE.** A lista de UFs vem da API de localidades do IBGE em ordem alfabética, e as cidades são carregadas de acordo com o estado escolhido.
- **Máscara de celular.** O número é formatado como `(00) 00000-0000` enquanto você digita.
- **Busca.** Um campo filtra a tabela por qualquer dado do cliente.

## Stack

HTML, CSS e JavaScript, com Bootstrap 5 para o layout e o modal, SweetAlert2 para a confirmação de exclusão e ícones do Iconify, tudo por CDN.

## Rodando localmente

Clone o repositório e abra o `index.html` no navegador. É preciso estar conectado à internet para carregar as bibliotecas e a API do IBGE.

---

Feito por [Roberto](https://github.com/RobertoDev3).
