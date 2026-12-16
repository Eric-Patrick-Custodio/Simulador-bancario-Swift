# Simulador Bancário em Swift

Programa de terminal que simula as operações básicas de um banco. Projeto acadêmico feito para praticar Swift.

## Funcionalidades

- Criar conta, entrar e sair
- Consultar saldo, depositar e transferir
- Conferir saldo, valor e conta de destino antes de cada transferência
- Acesso de administrador, que lista todas as contas

## Como executar

Precisa do [Swift](https://www.swift.org/install/).

```bash
swiftc code.swift -o banco
./banco
```

No Windows, use `swiftc code.swift -o banco.exe` e depois `.\banco.exe`.

## Contas de teste

| Número | Senha | Tipo |
|---|---|---|
| 0000 | admin | Administrador |
| 0001 | djasfrwue4wq | Usuário |
| 0002 | 483950rfjwklf | Usuário |
| 0003 | senha | Usuário |

As contas são fictícias e ficam só na memória: ao fechar o programa, as alterações se perdem.

## O que pratiquei

Funções, tuplas, arrays, optionals, `guard`, `switch` e tratamento da entrada do usuário.
