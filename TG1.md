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

**Selecionar estacionamento** - motorista seleciona o estacionamento que deseja verificar as vagas, de acordo com a localização previamente compartilhada com o app.
**Reservar vaga** - Motorista analisa quais vagas estão livres (como um sistema de ingressos de cinema), clica onde deseja estacionar e então reserva a vaga.
**Classificar vaga como indisponível** - caso a vaga que o motorista deseja estacionar esteja com algum problema e não esteja desabilitada, o usuário marca a vaga no aplicativo como indisponível podendo ou não indicar o motivo.

### Gerente: 
**Habilitar vagas** - Se vagas estiverem previamente classificadas como indisponíveis ou criarem mais vagas para o estacionamento, o gerente pode as habilitar.
**Desabilitar vagas** - caso vagas estiverem entrando para manutenção ou ocorra qualquer outro problema, o gerente pode desabilitá-las. 

### Administrador: 
**Analisar quantidade de carros no dia** - caso queira ver a quantidade de carros que estacionaram durante o dia, pode gerar um relatório resumido por hora de carros que estacionaram lá, calculados pelos sensores presentes sobre as vagas.
**Analisar vagas mais disputadas** - gerar relatórios de vagas que mais estacionaram carros

## 3. Descrever 1 caso de uso crítico/mais importante do sistema de forma completa;

<img width="376" alt="Captura de Tela 2023-08-28 às 11 55 58" src="https://github.com/MatAfonso/AplicativoVagasEstacionamento/assets/84944531/a22a632c-bfa5-4843-979d-deef68d71a5e">

<img width="374" alt="Captura de Tela 2023-08-28 às 11 54 45" src="https://github.com/MatAfonso/AplicativoVagasEstacionamento/assets/84944531/74f36875-0f1a-4e3d-9d54-2b29236fd611">



## 4. Desenvolver um diagrama de caso de uso UML para facilitar a visualização dos casos de uso listados no item 1.

![UseCaseDiagram1](https://github.com/MatAfonso/AplicativoVagasEstacionamento/assets/84944531/3e4889bd-6114-47b9-8692-003308fa3596)

































































