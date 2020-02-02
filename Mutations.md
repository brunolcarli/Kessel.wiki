
## profileRegister

Registra um profile no sistema

- **Inputs**:
    + `discordId` : **String** : Id discord do usuário (`@username`) : **Obrigatório**

```js
mutation{
  profileRegister(input:{
    discordId: "baz"
  }){
    profile{
      id
      discordId
      expEarned
    }
  }
}
```

Resposta:

```json
{
  "data": {
    "profileRegister": {
      "profile": {
        "id": "UHJvZmlsZVR5cGU6Mw==",
        "discordId": "spam",
        "expEarned": 0
      }
    }
  }
}
```

<hr />

## addItemToBag

Adiciona uma determinada quantidade `qt` de um determinado item na bolsa de um jogador. Se nenhuma quantidade for fornecida no input, o valor padrão será `1`.

**Inputs**:

- `discordId` : **String** : **Obrigatório**
- `itemName` : **String** : **Obrigatório**
- `qt` : **Int** : **Opcional**


```js
mutation{
    addItemToBag(
      input:{
        discordId: "baz"
        itemName: "Silvertape"
        qt: 3
  }){
    profile{
      bag{
        edges{
          node{
            item{
              name
            }
            stock
          }
        }
      }
    }
  }
}
```

Resposta:

```json
{
  "data": {
    "addItemToBag": {
      "profile": {
        "bag": {
          "edges": [
            {
              "node": {
                "item": {
                  "name": "Silvertape"
                },
                "stock": 19
              }
            }
          ]
        }
      }
    }
  }
}
```

<hr />

## removeItemFromBag

Remove uma quantidade `qt` de um determinado item da bolsa de um jogador. Se a quantidade não for fornecida o valor padrão será `1`.

**Inputs**:

- `discordId` : **String** : **Obrigatório**
- `itemName` : **String** : **Obrigatório**
- `qt` : **Int** : **Opcional**


```js
mutation{
  removeItemFromBag(input: {
    discordId: "baz"
    itemName: "Silvertape"
    qt: 4
  }){
    profile{
      bag{
        edges{
          node{
            item{
              name
            }
            stock
          }
        }
      }
    }
  }
}
```

Resposta:

```json
{
  "data": {
    "removeItemFromBag": {
      "profile": {
        "bag": {
          "edges": [
            {
              "node": {
                "item": {
                  "name": "Silvertape"
                },
                "stock": 15
              }
            }
          ]
        }
      }
    }
  }
}
```