# LIMA
# Exercícios Práticos de XML – Identificação e Correção de Erros

## Objetivo

Identificar erros de sintaxe em documentos XML e realizar as correções necessárias, seguindo as regras da linguagem.
---
## Exercício 1 – Cadastro de Livro

### Erro encontrado
A tag `<titulo>` foi aberta, mas não foi fechada, tornando o documento XML errado.

### Correção realizada
Foi adicionada a tag de fechamento `</titulo>` para manter a estrutura correta do XML.
---
## Exercício 2 – Cadastro de Aluno

### Erro encontrado
Os atributos da tag `<aluno>` estavam escritos de forma incorreta, sem separação adequada entre eles.

### Correção realizada
Os atributos `matricula` e `curso` foram separados corretamente e mantidos entre aspas.
---
## Exercício 3 – Empresa

### Erro encontrado
A declaração XML estava com a versão escrita sem aspas e o caractere especial `&` foi utilizado diretamente no nome da empresa.

### Correção realizada
A versão foi escrita corretamente entre aspas e o caractere `&` foi substituído por `&amp;`, conforme as regras do XML.
---
## Exercício 4 – Pedido de Venda

### Erro encontrado
As tags `<cliente>` e `<itens>` estavam fechadas na ordem incorreta, deixando a estrutura do documento inválida.

### Correção realizada
As tags foram reorganizadas para que cada elemento fosse fechado corretamente, respeitando a hierarquia do XML.
---
## Exercício 5 – Cadastro de Produtos

### Erro encontrado
A tag `<nome produto>` possuía um espaço no nome, o que não é permitido em XML.

### Correção realizada
O nome da tag foi alterado para `<nome_produto>`, seguindo as regras de nomenclatura do XML.
---
## Exercício 6 – Sistema Escolar

### Erro encontrado
O atributo `curso` estava sem aspas, a primeira tag `<disciplina>` não possuía fechamento e o caractere `&` foi utilizado diretamente no conteúdo.

### Correção realizada
Foram adicionadas as aspas ao atributo `curso`, a tag `<disciplina>` foi fechada corretamente e o caractere `&` foi substituído por `&amp;`.
---