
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