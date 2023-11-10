# Diagrama de componentes

![ComponentDiagram1](https://github.com/MatAfonso/AplicativoVagasEstacionamento/assets/84944531/2c4ca738-943c-473d-8239-547c0133c677)

## Motivo de Cada componente:

* InutilizacaoVagas - Fornece a informação ao banco de dados se o gerente por ventura, desativou alguma vaga do estacionamento. 
* Reservas - Fornece ao Banco de Dados a vagas reservadas pelo aplicativo, pelos usuários, antes de realmente estacionar. 
* Sensor - Fornece ao Banco de Dados, quais vagas estão ou não vagas.
* SGBD - Recebe as informações da InutilizacaoVagas, Reservas e Sensor e fornece quais vagas estão vagas ou não, quais estão reservadas ou não e os dados do estacionamento, para VagasUtilizadas e GeradorRelatorios, respectivamente. 
* GeradorRelatorios - Recebe os dados da utilização do estacionamento do Banco de Dados, para gerar os relatórios para o administrador do sistema. 
* VagasUtilizadas - Recebe as informações do Banco de Dados sobre quais vagas estão livres, quais reservadas e quais utilizadas, para assim mostrar ao usuário a situação daquele estacionamento. 