### Tópicos:

* [Criando uma nova transferência](#criando-uma-nova-transferência)
* [Obtendo dados de uma transferência criada](#obtendo-dados-de-uma-transferência-criada)
* [Obtendo uma lista de transferências](#obtendo-uma-lista-de-transferências)
* [Cancelando uma transferência](#cancelando-uma-transferência)


### Criando uma nova transferência

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**amount**|_int_|Valor, em centavos, a ser transferido para uma determinada conta bancária.|`13000`|

#### Exemplo

```
using PagarMe;
using PagarMe.Model;

PagarMe.PagarMeService.DefaultApiKey = "SUA_API_KEY";

var transfer = new Transfer {
  Amount = 1000	
};
transfer.Save ();
Console.WriteLine (transfer);

```

### Obtendo dados de uma transferência criada

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**transfer_idd**|_int_|ID da transferência desejada.|`74964`|

#### Exemplo

```
using PagarMe;
using PagarMe.Model;

PagarMe.PagarMeService.DefaultApiKey = "SUA_API_KEY";

var transfer = PagarMeService.GetDefaultService ().Transfers.Find ("74964");
```


### Obtendo uma lista de transferências

#### Exemplo

```
using PagarMe;
using PagarMe.Model;

PagarMe.PagarMeService.DefaultApiKey = "SUA_API_KEY";

var transfers = PagarMeService.GetDefaultService ().Transfers.FindAll (new Transfer());
```


### Cancelando uma transferência

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**transfer**|_Model\Transfer_|Objeto da classe `Transfer`.|`new Transfer().find("74964");`|

#### Exemplo

```
PagarMeService.DefaultApiKey = "SUA_API_KEY";
var transfer = PagarMeService.GetDefaultService().Transfers.Find("480");
transfer.CancelTransfer();


```

