### Sistema integrado para gestão de Vendas e Suprimentos

### 1. Introdução

O SIGVS é um sistema integrado de vendas e suprimentos que tem como objetivo promover uma interação entre todos os departamentos e processos de uma empresa. O maior beneficio esta relacionado ao fato de que, por meio deste sistema, as informações de uma empresa não ficam restritas apenas a uma área. A área de compras, por exemplo, tem um acesso direto à informações do setor financeiro e vice-versa.

### 2. Funcionalidades
| ID | Título | Descrição | Prioridade | Critérios de Aceitação |
|---|---|---|---|---|
| **REQ09** | Cadastro do Cliente | Como vendedor eu quero cadastrar o cliente de maneira que seja possível registrar a fatura no CPF do cliente. | **Baixo** | **Atributos obrigatórios:** CPF, nome, CEP, complemento, e-mail, data do cadastro.<br> **Regras de Negócio:** <br> O **CPF** não deve estar cadastrado.|
| **REQ16** | Registro de Fatura | Como um **vendedor**, eu quero **registrar a fatura no sistema**, de maneira que seja possível gerar a fatura de cobrança para os clientes. | **Alto** | **Atributos obrigatórios:** CPF, data de vencimento, Data de Emissão, Serviço, Valor. <br> **Regras de Negócio:** <br> **(R1)** O **CPF** deve estar cadastrado no sistema de gestão de clientes. **(R2)** A descrição do **serviço** prestado é **obrigatória**. **(R3)** A **data de vencimento** não deve ser menor que a data atual. **(R4)** A **data de emissão** é **obrigatória**. O **valor** deve ser **maior que zero**. |

