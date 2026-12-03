# Lista 8 — exercícios de revisão (listas)
> 📘 Repositório de estudo · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

Resolvendo questões propostas utilizando lista 
Questões: 


1. Crie um programa para gerenciar uma lista de produtos de um estabelecimento, cada produto tem um nome e um preço. No final do programa, o usuário deve decidir se irá adicionar mais de um produto, exibir todos os produtos cadastrados ou excluir um produto pelo nome.


2. Crie um programa para gerenciar uma lista de candidatos de um vestibular, cada candidato tem número de matrícula e uma nota. No final do programa, o usuário deve decidir se irá adicionar mais de um candidato, exibir todos os candidatos cadastrados ou excluir um candidato pelo número de matrícula.


3. Crie um programa para gerenciar o cardápio de um restaurante. Cada prato tem um nome e pode conter diversos ingredientes. No final do programa, o usuário deve decidir se irá adicionar mais de um prato, exibir todos os pratos cadastrados ou excluir um prato pelo nome. 

## O que pratiquei aqui
- `ArrayList` para gerenciar produtos, candidatos e cardápio (adicionar, listar, excluir)
- Menu no console com `Scanner`
- Um pacote por tema (`listadeprodutos`, `Listadecandidatos`, `cardapioderestaurante`)

## Stack
- Java · projeto IntelliJ (sem Maven/Gradle)

## Como rodar
Sem build: abra a pasta no IntelliJ e rode `src/listadeprodutos/MainProdutos.java`.

## Por onde começar a ler
- [`src/listadeprodutos/ListaDeProdutos.java`](src/listadeprodutos/ListaDeProdutos.java) — regras da lista
- [`src/listadeprodutos/MainProdutos.java`](src/listadeprodutos/MainProdutos.java) — menu executável
- [`src/Listadecandidatos/ListaDeCandidatos.java`](src/Listadecandidatos/ListaDeCandidatos.java) — candidatos

## O que eu faria diferente hoje
- Usar `Map` pelo nome/matrícula e streams para filtrar.
- Testar as regras de lista com JUnit 5.
