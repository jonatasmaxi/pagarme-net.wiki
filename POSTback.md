### Tópicos:

* [Retornando todos os POSTbacks](#retornando-todos-os-postbacks)
* [Retornando um POSTback](#retornando-um-postback)
* [Reenviando um POSTback](#reenviando-um-postback)
* [Validando um POSTback](#validando-um-postback)


### Retornando todos os POSTbacks

#### Exemplo

```
PagarMeService.DefaultApiKey = "ak_test_grXijQ4GicOa2BLGZrDRTR5qNQxJW0";
var postbacks = PagarMeService.GetDefaultService().Transactions.Find("314578").Postbacks.FindAll(new Postback());
```

### Retornando um POSTback

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**Transaction**|_Mmodel\Transaction_|Objeto `Transaction` contendo o id da transação relacionado ao postback| `new Transaction().find('id');`|
|**postbackId**|_string_|Id do postback a ser consultado| `po_ciat6ssga0022k06ng8vxg`
#### Exemplo

```
PagarMeService.DefaultApiKey = "ak_test_grXijQ4GicOa2BLGZrDRTR5qNQxJW0";
var postback = PagarMeService.GetDefaultService().Transactions.Find("314578").Postbacks.Find("po_ciat6ssga0022k06ng8vxg");
```

### Reenviando um POSTback

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**Transaction**|_me\pagar\model\Transaction_|Objeto `Transaction` contendo o id da transação relacionado às análises| `new Transaction().find('id')`|
|**postbackId**|_String_|Id do postback a ser reenviado| `po_ciat6ssga0022k06ng8vxg`
#### Exemplo

```
PagarMeService.DefaultApiKey = "SUA_API_KEY";
var postback = PagarMeService.GetDefaultService().Transactions.Find("1662527").Postbacks.Find("po_cj4haa8l4131bpi73glgzbnpp");
postback.Redeliver();
```


### Validando um POSTback

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**payload**|_String_|Conteúdo do payload recebido| `data=false&random=postback&any=content`|
|**signature**|_String_|Assinatura do postback, contido no header `X-Hub-Signature`| `sha1=0c533b2efaccae059e741a50babd3e3dd51d466b`
#### Exemplo
                
```
```