# Diagrama de Sequência com Padrões GRASP

![reservaVaga](https://github.com/MatAfonso/AplicativoVagasEstacionamento/assets/84944531/c974f400-1ea7-4045-93f4-a4c0a83da7ba)

## Padrões utilizados na criação do diagrama de sequência

* **GRASP - Controlador** - controllerEstacionamento recebe e coordena todas as operações do sistema
* **GRASP - Criador** - Após a confirmação do resumo, o controller cria o objeto reserva. Isso, pois B tem os dados iniciais de A, que serão passados para A quando ele for criado. Nesse caso, B é um especialista em relação à criação de A