### Tópicos:

* [Criando uma assinatura de cartão de crédito](#criando-uma-assinatura-de-cartão-de-crédito)
* [Criando uma assinatura de boleto](#criando-uma-assinatura-de-boleto)
* [Obter uma assinatura cadastrada](#obter-uma-assinatura-cadastrada)
* [Listando assinaturas cadastradas](#listando-assinaturas-cadastradas)
* [Atualizando uma assinatura](#atualizando-uma-assinatura)
* [Cancelando uma assinatura](#cancelando-uma-assinatura)
* [Transações em uma assinatura](#transações-em-uma-assinatura)

### Criando uma assinatura de cartão de crédito

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**plan**|_\me\pagar\model\Plan_|Objeto da classe `Plan`.|`new Plan()`|
|**card**|_\me\pagar\model\Card_|Objeto da classe `Card`.|`new Card()`|
|**customer**|_\me\pagar\model\Customer_|Objeto da classe `Customer()`.|`new Customer()`|
|postbackUrl|_String_|URL onde nosso sistema irá enviar requisições informando a cada alteração de status da assinatura em questão. Valor default: `null`.|`http://requestb.in/zyn5obzy`|
|metadata|_array_|Você pode passar dados adicionais na criação da transação para posteriormente filtrar estas na nossa dashboard. Valor default: `null`.|`['idProduto' => 13933139]`|

#### Exemplo

```
PagarMeService.DefaultApiKey = "SUA_API_KEY";

Subscription subscription = new Subscription
{
		PaymentMethod = PaymentMethod.CreditCard,
  	CardNumber = "4901720080344448",
		CardHolderName = "Jose da Silva",
		CardExpirationDate = "1215",
		CardCvv = "123"
};

Customer customer = new Customer
{
		Email = "api@test.com"  
};

subscription.Customer = customer;

subscription.Save();

```

**OBS:** Para criar uma nova assinatura utilizando apenas o `card_hash` é necessário a criação de um cartão passando um array onde conste o `card_hash` e utilizar esse cartão na criação da Assinatura conforme exemplo anterior

### Criando uma assinatura de boleto

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**plan**|_\Model\Plan_|Objeto da classe `Plan`.|`new Plan()`|
|**customer**|_\Model\Customer_|Objeto da classe `Customer()`.|`new Customer()`|
|postbackUrl|_string_|URL onde nosso sistema irá enviar requisições informando a cada alteração de status da assinatura em questão. Valor default: `null`.|`http://requestb.in/zyn5obzy`|
#### Exemplo

```
     TBD
```

### Obter uma assinatura cadastrada

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**subscriptionId**|_int_|Id da assinatura.|`60997`|

#### Exemplo

```
PagarMeService.DefaultApiKey = "SUA_API_KEY";

var subscription = PagarMeService.GetDefaultService().Subscriptions.Find("60997");
```


### Listando assinaturas cadastradas

#### Exemplo

```
PagarMeService.DefaultApiKey = "SUA_API_KEY";

var subscriptions = PagarMeService.GetDefaultService().Subscriptions.FindAll(new Subscription());
```



### Atualizando uma assinatura

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**subscription**|_\me\pagar\model\Subscription_|Objeto da classe `Subscription`.|`new Subscription()`|


#### Exemplo

```
PagarMeService.DefaultApiKey = "SUA_API_KEY";

var subscription = PagarMeService.GetDefaultService().Subscriptions.Find("205881");

subscription.PaymentMethod = PaymentMethod.CreditCard;
subscription.Card = PagarMeService.GetDefaultService().Cards.Find("card_cj41mpuhc01bb3f6d8exeo072");
subscription.Plan = PagarMeService.GetDefaultService().Plans.Find(166234);
subscription.Save();

```

### Cancelando uma assinatura

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**subscription**|_\me\pagar\model\Subscription_|Objeto da classe `Subscription`.|`new Subscription()`|

#### Exemplo

```
PagarMeService.DefaultApiKey = "SUA_API_KEY";
var subscription = PagarMeService.GetDefaultService().Subscriptions.Find("205880");
subscription.Cancel();

```

### Transações em uma assinatura


#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**subscription**|_\me\pagar\model\Subscription_|Objeto da classe `Subscription`.|`new Subscription()`|

#### Exemplo

```

TBD

```