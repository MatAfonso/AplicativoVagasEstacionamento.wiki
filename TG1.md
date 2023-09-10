# Cenário de negócio / Concepção

## 1. O problema ou oportunidade percebida;

O problema percebido é o da dificuldade de se encontrar uma vaga em um estacionamento lotado, principalmente em datas comemorativas ou dias de pico.

## 2. A razão ou justificativa para esta demanda;

Evitar o estresse do cliente ao ficar procurando por vagas e diminuir o congestionamento dentro do próprio estacionamento.

## 3. A descrição sucinta do produto de software que será produzido;

Neste produto utilizaremos dados recebidos pelos sensores e câmeras presentes no estacionamento, dai através do sistema o usuário poderá visualizar se há vagas disponíveis no estacionamento e o local em que se encontram, podendo reservá-las para que os demais usuários do App não as vejam mais como disponível.

## 4. Identifique os clientes, usuários e demais envolvidos/impactados com o produto;

Clientes: donos de estacionamentos e locais comerciais.
Usuários: motoristas e passageiros.
Demais envolvidos: lojas e estabelecimentos.

## 5. Identifique os principais critérios de qualidade para o produto.

Atualização em tempo real, fácil navegação e leitura correta dos dados.

# Modelo de caso de uso

## 1. Identificar casos de uso de negócio por ator(cumprir metas do usuário);

![image](https://github.com/MatAfonso/AplicativoVagasEstacionamento/assets/84944531/c2cc199d-0d96-4286-b3ca-0ec11e3894eb)

## 2. Descrever os casos de uso de forma resumida;

### Motorista / Passageiro:

**Selecionar estacionamento** - Motorista chega ao estacionamento que deseja estacionar, acessa o aplicativo que mostra estacionamentos próximos a ele, de acordo com a localização previamente compartilhada, e seleciona o local onde está.
**Reservar vaga** - Sistema apresenta as vagas que estão livres no estacionamento em que está localizado, o usuário seleciona a vaga que mais o interessar, filtrando por descoberta, coberta ou preferencial e então faz a reserva da vaga desejada.
**Classificar vaga como indisponível** - Usuário chega a vaga previamente selecionada mas a vaga está com algum problema, ele então clica na vaga dentro do aplicativo, abrindo a tela de detalhes, onde ele seleciona para classificar a vaga como indisponível, a desabilitando.

### Gerente: 
**Habilitar vagas** - Dentro da tela de gerente, o usuário gerente pode habilitar novamente vagas que antes estavam desabilitas, selecionando a vaga desejada e selecionando a opção ativar vaga.
**Desabilitar vagas** - Dentro da tela de gerente o usuário gerente seleciona a vaga que deseja desabilitar, seleciona a opção para desabilitar a vaga, o sistema pergunta qual o motivo pela seleção e o gerente então indica por meio do teclado. 

### Administrador: 
**Analisar quantidade de carros no dia** - O usuário administrador seleciona na tela da administração relatório de carros, o sistema então aponta se o usuário deseja filtrar por mês, dia ou hora, após isso, o sistema gera um relatório da quantidade de carros passados, de acordo com a leitura dos sensores presentes nas vagas.
**Analisar vagas mais disputadas** - Dentro da tela da administração, o usuário administrador seleciona a opção de relatório de vagas, o sistema aponta um filtro de mês, dia ou hora, e após a resposta do usuário, gera um relatório por desenho de vagas e número das vagas mais disputadas naquele período de tempo.

## 3. Descrever 1 caso de uso crítico/mais importante do sistema de forma completa;

<img width="376" alt="Captura de Tela 2023-08-28 às 11 55 58" src="https://github.com/MatAfonso/AplicativoVagasEstacionamento/assets/84944531/a22a632c-bfa5-4843-979d-deef68d71a5e">

<img width="374" alt="Captura de Tela 2023-08-28 às 11 54 45" src="https://github.com/MatAfonso/AplicativoVagasEstacionamento/assets/84944531/74f36875-0f1a-4e3d-9d54-2b29236fd611">



## 4. Desenvolver um diagrama de caso de uso UML para facilitar a visualização dos casos de uso listados no item 1.

![UseCaseDiagram1](https://github.com/MatAfonso/AplicativoVagasEstacionamento/assets/84944531/768cffdd-29ce-4a25-8b22-d7c873df3b34)
































































