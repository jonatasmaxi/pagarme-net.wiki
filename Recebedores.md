### Tópicos:

* [Criando um recebedor](#criando-um-recebedor)
* [Retornando todos os recebedores](#retornando-todos-os-recebedores)
* [Retornando um recebedor](#retornando-um-recebedor)
* [Atualizando um recebedor](#atualizando-um-recebedor)
* [Saldo geral de um recebedor específico](#saldo-geral-de-um-recebedor-específico)

#### Criando um recebedor

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**bank_account_id**|int|Id de uma conta bancária existente|`17490076`|
|transferInterval|_TransferInterval_|Frequência na qual o recebedor irá ser pago. Valor default: null|`daily`, `weekly`, `monthly`|
|transfer_day|_int_|Dia no qual o recebedor vai ser pago. Valor default: null|0 para `daily`, de 1 à 5 para `weekly`, de 1 e 31` para `monthly`|
|transfer_enabled|_boolean_|Variável que indica se o recebedor pode receber os pagamentos automaticamente. Valor default: `false`|`true`|
|automaticAnticipationEnabled|_boolean_|Identifica se o recebedor está habilitado para receber automaticamente ou não o valor disponível para antecipação. Valor default: `false`|`true`
|anticipatableVolumePercentage|_int_|Porcentagem do valor passível de antecipação que será antecipado automaticamente. Valor default: `0`|42|

#### Exemplo
```
PagarMeService.DefaultApiKey = "SUA_API_KEY";

Recipient recipient = new Recipient();
recipient.TransferInterval = TransferInterval.Weekly;
recipient.TransferDay = 5;
recipient.TransferEnabled = true;
recipient.BankAccount = PagarMeService.GetDefaultService().BankAccounts.Find("4840");
recipient.Save();


```

#### Retornando todos os recebedores

#### Exemplo

```
using PagarMe;
using PagarMe.Model;

PagarMeService.DefaultApiKey = "SUA_API_KEY";
var recipients = PagarMeService.GetDefaultService ().Recipients.FindAll (new Recipient());

```

#### Retornando um recebedor

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**recipient_id**|_string_|Id de recebedor desejado|re_cj3g1cml000e75f6ehjnpsl9y|

#### Exemplo
```
PagarMeService.DefaultApiKey = "SUA_API_KEY";

var recipientId = "re_cixm61j7e00doin6de8ocgttb";
var recipient = PagarMeService.GetDefaultService().Recipients.Find(recipientId);

```

#### Atualizando um recebedor

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**recipient**|_Model\Recipient_|Objeto `Recipient` coms os atributos atualizados|`new \PagarMe\Sdk\Recipient\Recipient`|

#### Exemplo
```
using System.Net;
using PagarMe;

PagarMeService.DefaultApiKey = "SUA_API_KEY";
var recipient = new Recipient()
{
  Id = "re_cj3g1cml000e75f6ehjnpsl9y",
  TransferInterval = TransferInterval.Monthly,
  TransferDay = 15,
  TransferEnabled = true,
  AnticipatableVolumePercentage = 50,
  BankAccount = new BankAccount()
  {
    Id = "17473365"
  }
};
recipient.Save();
```


#### Saldo geral de um recebedor específico

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**Recipient**|_Model\Recipient_|Objeto `Recipient`|`var recipient = PagarMeService.GetDefaultService().Recipients.Find(recipientId);`|

#### Exemplo
```
using PagarMe;
using PagarMe.Model;

PagarMe.PagarMeService.DefaultApiKey = "SUA_API_KEY";

var recipientId = "re_cixm61j7e00doin6de8ocgttb";
var recipient = PagarMeService.GetDefaultService().Recipients.Find(recipientId);
var available = recipient.Balance.Available;
var waitingFunds = recipient.Balance.WaitingFunds;
var transferred = recipient.Balance.Transferred;
```
