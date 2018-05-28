### Tópicos:

* [Criando um novo cartão para uso futuro](#criando-um-novo-cartão-para-uso-futuro)
* [Obtendo um cartão já criado](#obtendo-um-cartão-já-criado)
* [Criando um novo cartão para uso futuro com o card_hash](#criando-um-novo-cartão-para-uso-futuro-com-o-card_hash)

### Criando um novo cartão para uso futuro

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**cardNumber**|_string_|Número do cartão, por extenso.|`4242424242424242`|
|**HolderName**|_string_|Nome do portador do cartão, conforme escrito no cartão.|`JOHN DOVE`|
|**ExpirationDate**|_string_|Data de expiração do cartão, no formato `MMAA`.|`0722`|
|**Cvv**|_string_|Código de verificação de segurança do cartão|`909`|
#### Exemplo

```
PagarMeService.DefaultApiKey = "SUA_API_KEY";
PagarMeService.DefaultEncryptionKey = "SUA_ENCRYPTION_KEY";

Card card = new Card();
card.Number = "4018720572598048";
card.HolderName = "Aardvark Silva";
card.ExpirationDate = "1122";
card.Cvv = "123";

card.Save();

```


### Obtendo um cartão já criado

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**card_id**|_string_|ID de um Cartão já criado.|`card_ci6y37h16wrxsmzyi`|

#### Exemplo

```
PagarMeService.DefaultApiKey = "SUA_API_KEY";

var card = PagarMeService.GetDefaultService().Cards.Find("card_cj428xxsx01dt3f6dvre6belx");
```


### Criando um novo cartão para uso futuro com o `card_hash`

#### Descrição

**negrito**: obrigatório

|PARÂMETRO|TIPO|DESCRIÇÃO|EXEMPLO|
|:----|:----|:----|:----|
|**cardHash**|_String_|card_hash gerado pelo `front-end`.|`809635_nXrb+ENSsCnsYHV4j7PFGJnjm0qg0sRPY7NsUAqLTOeTQAFwFMsmTLnoA8ThZrcTubg/VnaPTRNPn1xwevYx8VO+RAJ/sQ35O7f+WcfnWUNqhgi3zvhdPNm47WfroxELStw5iIYyMJ5IaAv+Al5Y4DslbY2chlj7YnMWPfpU9EEWM9a6eIGGog3mOuTO8WBRhJcJpiyEtUxBfU+RJJu747Dqb3DWzpd368Slzp8b07ROPb3T4DlhKFujqx7K/OBNcC5yyCknRgeUHiSSZWUeZovqlWAJCF/HvcFppl6axOT5br8ZDnqsg6QGH4UoGOPIpp4ccQp7zKXb4amsxSQr3Q==`|

_Exemplo de como gerar o `card_hash` [aqui](https://docs.pagar.me/v2017-08-28/reference#gerando-card_hash-manualmente)_.

#### Exemplo

```
    TBD
```

