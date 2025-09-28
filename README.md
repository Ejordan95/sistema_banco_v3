# Sistema Bancário V3

Projeto do Curso Python da DIO

Nesta versão do projeto, foi atualizado a implementação do sistema bancário para, armazenar os dados de clientes e contas bancárias em objetos ao invés de dicionário.

O foco deste projeto é trabalhar com POO.

---
## Regras de cada função
### Depósito
* Todos os depósitos devem ser registrados em uma váriavel;
* O valor não pode ser negativo;
* Todas operações devem ser registradas em Extrato.

### Saque
* * O Sistema permite três saques por dia;
* Limite de saque de R$ 500 por dia;
* Caso uma das opções acima apresentar erro, exibir mensagem;
* Caso não tenha saldo apresentar mensagem de saldo insuficiente;
* Todas as operações devem ser registradas em Extrato.

### Extrato
* * Deve listar toas as operações;
* No final Mostrar o saldo atual da conta;
* Se não não tiver movimentações, exibir (*Não foram realizadas movimentações.*)

### Criar usuário
* O Programa deve armazenar os usuários em lista;
* Composição do usuário:
    * Nome;
    * Data de nascimento;
    * CPF;
    * Endereço: (Logradouro, nro, bairro, cidade/sigla estado);
* Não pode cadastrar 2 usuários com o mesmo CPF.

### Criar Conta
* O Programa deve armazenar contas em lista;
* Composição da conta:
    * Agência;
    * Número da conta;
    * Usuário.
* Número da conta é sequencial;
* Número da agência é fixo.
* Um usuário pode ter mais de uma conta, mas uma conta pertence somente a um usuário.

### Listar conta
* Exibir lista de contas;
* Composição da lista:
    * Agência;
    * Número da conta;
    * Nome do titular.

### Observações
* É possível um usuário ter mais de uma conta, porém no momento das transações não é possível especificar a conta.
