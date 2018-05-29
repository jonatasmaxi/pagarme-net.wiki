### Tópicos

* [Saldo geral das operações de sua empresa](#saldo-geral-das-operações-de-sua-empresa)

### Saldo geral das operações de sua empresa

#### Exemplo

```
PagarMeService.DefaultApiKey = "SUA_API_KEY";
var balance = PagarMeService.GetDefaultService().Recipients.Find("ID_RECEBEDOR_PRINCIPAL").Balance;

```