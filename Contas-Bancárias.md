### Tópicos:

* [Cadastrar uma nova conta bancária](#cadastrar-uma-nova-conta-bancária)
* [Obter dados de uma conta bancária cadastrada](#obter-dados-de-uma-conta-bancária-cadastrada)
* [Obter lista de contas bancárias cadastradas](#obter-lista-de-contas-bancárias-cadastradas)

### Cadastrar uma nova conta bancária

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**bank_code**|_string_|Código do banco. Deve conter 3 caracteres, apenas números.|`341`|
|**agencia**|_string_|Agência onde a conta foi criada. Limite de 5 caracteres, apenas números.|`0932`|
|**conta**|_string_|Número da conta bancária.|`58054`|
|**conta_dv**|_string_|Dígito validador da conta bancária.|`5`|
|**document_number**|_string_|Documento identificador do titular da conta (CPF ou CNPJ).|`26268738888`|
|**legal_name**|_string_|Nome completo (se pessoa física) ou razão social (se pessoa jurídica).|`API BANK ACCOUNT`|
|**agencia_dv**|_string_|Dígito validador da agência bancária. Valor default: `null`.|`1`|
|**type**|_BankAccount.Type_|Tipo de conta bancária, valor default: `conta_corrente`.|`conta_corrente`, `conta_poupanca`, `conta_corrente_conjunta`, `conta_poupanca_conjunta`|

#### Exemplo

```
PagarMeService.DefaultApiKey = "ak_test_grXijQ4GicOa2BLGZrDRTR5qNQxJW0";

BankAccount b = new BankAccount();
b.Agencia = "0192";
b.AgenciaDv = "0";
b.Conta = "03245";
b.ContaDv = "0";
b.BankCode = "341";
b.DocumentNumber = "26268738888";
b.LegalName = "API BANK ACCOUNT";
b.Save();

```


### Obter dados de uma conta bancária cadastrada

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**bankAccountId**|_int_|ID de um Cartão já criado.|`4840`|

#### Exemplo

```
PagarMeService.DefaultApiKey = "SUA_API_KEY";

var account = PagarMeService.GetDefaultService().BankAccounts.Find("17365090");



```

### Obter lista de contas bancárias cadastradas


#### Exemplo

```
PagarMeService.DefaultApiKey = "ak_test_grXijQ4GicOa2BLGZrDRTR5qNQxJW0";

var accounts = PagarMeService.GetDefaultService().BankAccounts.FindAll(new BankAccount());

```
