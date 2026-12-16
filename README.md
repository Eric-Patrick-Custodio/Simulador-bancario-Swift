# Simulador Bancário em Swift

Projeto desenvolvido como atividade acadêmica, com o objetivo de criar um simulador bancário utilizando a linguagem Swift.

O programa simula algumas operações básicas de um banco, permitindo criar contas, realizar login, consultar saldo, efetuar depósitos e transferências entre contas. Também possui um acesso administrativo para visualizar todas as contas cadastradas.

Sobre o projeto

O simulador foi desenvolvido para praticar conceitos de programação utilizando Swift. A aplicação funciona pelo terminal, com menus interativos que permitem ao usuário escolher as operações disponíveis.

Cada conta possui um número, uma senha, um saldo e uma identificação que determina se ela possui privilégios administrativos.

O programa também possui contas previamente cadastradas para facilitar os testes e a utilização inicial.

Funcionalidades

Criar conta: permite cadastrar uma nova conta bancária, informando número e senha.

Login: permite acessar uma conta utilizando seu número e senha.

Consultar dados: exibe o número da conta e o saldo disponível.

Depósito: permite adicionar valores ao saldo da conta.

Transferência: permite transferir dinheiro para outra conta cadastrada.

Validação de operações: verifica informações como saldo disponível, valores positivos e existência das contas.

Logout: encerra a sessão da conta atual.

Acesso administrativo: permite visualizar todas as contas cadastradas e seus respectivos saldos.

Tecnologias utilizadas

Swift

Foundation

Organização do projeto

A estrutura do repositório é a seguinte:

Simulador-Bancario/
│
├── code.swift
│
└── README.md

O arquivo code.swift contém toda a implementação do simulador bancário, incluindo as funções de cadastro, autenticação, operações financeiras e menus de navegação.

Contas para teste

O programa possui algumas contas cadastradas inicialmente:

Número

Senha

Tipo

0000

admin

Administrador

0001

djasfrwue4wq

Usuário

0002

483950rfjwklf

Usuário

0003

senha

Usuário

As contas de usuário começam com saldos diferentes, permitindo testar as operações de depósito e transferência.

Como executar o projeto

Para executar o programa, é necessário ter o Swift instalado no computador.

1. Clone o repositório:

git clone URL_DO_REPOSITORIO

2. Entre na pasta do projeto:

cd Simulador-Bancario

3. Execute o programa:

swift code.swift

Após a execução, o menu principal será apresentado no terminal, oferecendo as opções de criar uma conta, realizar login ou sair.

Depois de acessar uma conta, o usuário terá acesso às operações disponíveis de acordo com seu tipo de conta.

Conceitos de programação utilizados

Durante o desenvolvimento do projeto, foram aplicados alguns conceitos importantes da linguagem Swift:

Funções: organização das operações do programa em diferentes funções.

Tuplas: utilizadas para representar os dados de cada conta bancária.

Arrays: armazenamento e gerenciamento das contas cadastradas.

Optionals: utilização de valores opcionais para controlar a conta atualmente conectada.

Guard: validação de condições antes da execução das operações.

Estruturas condicionais: utilização de if, else e switch para controlar o funcionamento do programa.

Estruturas de repetição: utilização de while e for para manter os menus ativos e percorrer as contas.

Manipulação de strings: tratamento das entradas fornecidas pelo usuário.

Objetivo do trabalho

O objetivo do projeto foi desenvolver um simulador bancário para colocar em prática os conhecimentos de programação e lógica adquiridos durante os estudos.

Através do desenvolvimento, foi possível trabalhar com a linguagem Swift, organizar funcionalidades em funções e implementar operações que simulam situações básicas de um sistema bancário.

Projeto acadêmico desenvolvido para fins educacionais.
