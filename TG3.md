# Especificação de requisitos

## Requisitos funcionais - Funcionalidade

- mostrar o histórico do usuário
- o sistema deve permitir o usuário compartilhar ou escrever a localização desejada
- o sistema deve apresentar uma lista de estacionamentos próximos
- o sistema deve mostrar características do estacionamento como horário de funcionamento e fotos
- o sistema deve apresentar o número de vagas disponíveis nos estacionamentos
- o sistema deve permitir o usuário reservar uma vaga disponível
- o sistema deve alertar quando a região não tiver estacionamentos com vagas disponíveis
- o sistema deve apresentar um filtro para vagas comuns, para deficientes, idosos ou gestantes
- o sistema deve mostrar ao usuário onde o carro está estacionado
- Os usuários devem receber informações sobre como acessar o estacionamento, como instruções de entrada e saída

## Requisitos não funcionais

### Segurança

- o sistema deve ter os dados dos clientes criptografados
- Para usuários da gerência, a autenticação deve ser realizada utilizando duplo fator de verificação
- para usuários de gerencia o sistema deve solicitar a troca de senha, mensalmente, não podendo repetir a mesma senha sequencialmente

### Usabilidade

- o sistema estar sempre atualizado para não duplicidade de reservas
- a pesquisa não deve demorar mais de 10 segundos para retornar os estacionamentos disponíveis
- o sistema deve ter uma interface amigável com o usuário
- o sistema deve ter o modo de cores para daltônicos


### Confiabilidade

- o sistema deve estar pronto para números altos de usuários, principalmente em datas comemorativas
- o sistema deve estar disponível com o mínimo de travamentos possível
- o sistema deve ser preciso nas localizações do estacionamento


### Manutenibilidade

- o sistema deve ter o código claro e de fácil compreensão


## Regras de negócio

| ID | Regra | Mutabilidade | Fonte |
| --- | --- | --- | --- | 
| 1 | Regras de ordem de reserva: primeiro usuário que reservar a vaga tem direito a estacionar. | Nenhuma. Regras do sistema | Casos de uso do sistema | 
| 2 | Regras de declaração de vaga: o gerente do sistema pode declarar vagas como comuns, deficiente, idosos ou gestante. | Alta. o gerente escolhe de acordo com a quantidade de vagas presentes no estacionamento | Requisitos funcionais do sistema |
| 3 | Regras de tempo de estacionamento: Pode haver ou não limites de tempo mínimo e máximo para as reservas | Alta. De acordo da preferência do gerente | Política do estacionamento |