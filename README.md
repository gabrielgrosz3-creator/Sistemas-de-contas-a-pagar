Sistema de Contas a Pagar em Java

Este projeto apresenta a implementação de um Sistema de Contas a Pagar em Java, desenvolvido utilizando o paradigma de programação estruturada.

O sistema foi desenvolvido em uma única classe principal (Principal), utilizando métodos para organizar as operações de cadastro, consulta, alteração, exclusão, baixa de contas e geração de relatórios.

Estrutura de Dados

Os dados das contas são armazenados utilizando vetores (arrays), permitindo o registro de até 100 contas.

Cada conta possui os seguintes atributos:

* Documento (long)
* Descrição (String)
* Beneficiário (String)
* Valor do débito (double)
* Saldo devedor (double)
* Data de vencimento (LocalDate)

Para armazenar essas informações, são utilizados vetores paralelos, nos quais cada posição representa uma conta cadastrada.

Também é utilizado o recurso DateTimeFormatter para trabalhar com as datas no formato dd/MM/yyyy.

Funcionalidades

O sistema disponibiliza as seguintes operações:

* Cadastro de contas a pagar.
* Consulta de contas por número do documento.
* Alteração de contas cadastradas.
* Exclusão de contas cadastradas.
* Baixa parcial ou total de contas.
* Atualização do saldo devedor após cada pagamento.
* Geração de relatórios e balanço de despesas.

Objetivo

Este projeto tem como objetivo desenvolver um sistema de gerenciamento de contas a pagar, demonstrando de forma prática a aplicação dos conceitos de programação estruturada em Java.

Durante o desenvolvimento, são utilizados conceitos como:

* Vetores (arrays).
* Métodos.
* Estruturas de repetição.
* Estruturas condicionais (if e switch).
* Manipulação de dados numéricos e textuais.
* Manipulação de datas com LocalDate.
* Interface gráfica por meio de JOptionPane.

O projeto possui finalidade acadêmica e busca demonstrar a aplicação dos conceitos fundamentais da linguagem Java na construção de um sistema de controle financeiro.
