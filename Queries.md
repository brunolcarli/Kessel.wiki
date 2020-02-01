

## apiVersion

Retorna a versão atual da API

- Return type: `string`

Exemplo de requisição:

```js
query{
  apiVersion
}
```

Resposta:

```json
{
  "data": {
    "apiVersion": "0.0.2"
  }
}
```

## profiles

Retorna os profiles cadastrados

- Return: `ProfileType` object

Exemplo de requisição:


```js
query{
  profiles{
    edges{
      node{
        id
        discordId
        expEarned
      }
    }
  }
}
```

Resposta:
```json
{
  "data": {
    "profiles": {
      "edges": [
        {
          "node": {
            "id": "UHJvZmlsZVR5cGU6MQ==",
            "discordId": "foo",
            "expEarned": 0
          }
        },
        {
          "node": {
            "id": "UHJvZmlsZVR5cGU6Mg==",
            "discordId": "baz",
            "expEarned": 0
          }
        }
      ]
    }
  }
}
```

## items

Retorna a listagem de items cadastrados no DB

- Returns: `ItemType` object

Exemplo de requisição:

```js
query{
  items{
    edges{
      node{
        id
        name
        description
      }
    }
  }
}
```

Resposta:

```json
{
  "data": {
    "items": {
      "edges": [
        {
          "node": {
            "id": "SXRlbVR5cGU6MQ==",
            "name": "Silvertape",
            "description": "Fita isolante mais poderosa do universo"
          }
        }
      ]
    }
  }
}
```