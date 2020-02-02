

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

<hr />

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
        isDead
        life
        actualPosition
        actualZone{
          zoneReference
        }
        actualArea{
          areaReference
          areaRowMaxSize
          areaColumnMaxSize
        }
        bag{
          edges{
            node{
              id
              name
              description
            }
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
    "profiles": {
      "edges": [
        {
          "node": {
            "actualArea": {
              "areaColumnMaxSize": 5,
              "areaReference": "Montanha 1",
              "areaRowMaxSize": 5
            },
            "actualPosition": [
              2,
              1
            ],
            "actualZone": {
              "zoneReference": "Montanha"
            },
            "bag": {
              "edges": [
                {
                  "node": {
                    "description": "Fita isolante mais poderosa do universo",
                    "id": "SXRlbVR5cGU6MQ==",
                    "name": "Silvertape"
                  }
                }
              ]
            },
            "discordId": "foo",
            "expEarned": 0,
            "id": "UHJvZmlsZVR5cGU6MQ==",
            "isDead": false,
            "life": 100
          }
        },
        {
          "node": {
            "actualArea": null,
            "actualPosition": null,
            "actualZone": null,
            "bag": {
              "edges": []
            },
            "discordId": "baz",
            "expEarned": 0,
            "id": "UHJvZmlsZVR5cGU6Mg==",
            "isDead": false,
            "life": 100
          }
        },
        {
          "node": {
            "actualArea": null,
            "actualPosition": null,
            "actualZone": null,
            "bag": {
              "edges": []
            },
            "discordId": "spam",
            "expEarned": 0,
            "id": "UHJvZmlsZVR5cGU6Mw==",
            "isDead": false,
            "life": 100
          }
        }
      ]
    }
  }
}
```

### Filtros

- `discordId` : **string**
- `isDead` : **Boolean**

Exemplo:

Retorna um profile específico

```js
query{
  profiles(discordId: "<@521431723272175656>"){
    edges{
      node{
        discordId
	life
      }
    }
  }
}
```

Retorna os jogadores mortos
```js
query{
  profiles(isDead: false){
    edges{
      node{
        discordId
	life
      }
    }
  }
}
```

<hr />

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

### Filtros

- `name` : **String**

Exemplo:

Busca um item chamado Silvertape

```js
query{
  items(name: "Silvertape"){
    edges{
      node{
        name
        description
      }
    }
  }
}
```

<hr />

## zones

Retorna as zonas do jogo

Exemplo de requisição:

```js
query{
  zones{
    edges{
      node{
        id
        zoneReference
        areas{
          edges{
            node{
              areaReference
              areaRowMaxSize
              areaColumnMaxSize
            }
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
    "zones": {
      "edges": [
        {
          "node": {
            "id": "Wm9uZVR5cGU6MQ==",
            "zoneReference": "Montanha",
            "areas": {
              "edges": [
                {
                  "node": {
                    "areaReference": "Montanha 1",
                    "areaRowMaxSize": 5,
                    "areaColumnMaxSize": 5
                  }
                },
                {
                  "node": {
                    "areaReference": "Montanha 2",
                    "areaRowMaxSize": 3,
                    "areaColumnMaxSize": 5
                  }
                }
              ]
            }
          }
        }
      ]
    }
  }
}
```

### Filtros

- `zoneReference_Icontains` : **String**

Exemplo:

Busca por uma zona que contenha "anha" em sua referência

```js
query{
  zones(zoneReference_Icontains: "anha"){
    edges{
      node{
        zoneReference
      }
    }
  }
}
```


<hr />

## areas

Retorna as areas do jogo

Exemplo de requisição:

```js
query{
  areas{
    edges{
      node{
        id
        areaReference
        areaRowMaxSize
        areaColumnMaxSize
      }
    }
  }
}
```

Resposta:

```json
{
  "data": {
    "zones": {
      "edges": [
        {
          "node": {
            "id": "Wm9uZVR5cGU6MQ==",
            "zoneReference": "Montanha",
            "areas": {
              "edges": [
                {
                  "node": {
                    "areaReference": "Montanha 1",
                    "areaRowMaxSize": 5,
                    "areaColumnMaxSize": 5
                  }
                },
                {
                  "node": {
                    "areaReference": "Montanha 2",
                    "areaRowMaxSize": 3,
                    "areaColumnMaxSize": 5
                  }
                }
              ]
            }
          }
        }
      ]
    }
  }
}
```

### Filtros

- `zoneReference_Icontains` : **string**

Busca as áreas de uma zona que contenha "Mont" em sua referência

```js
query{
  areas(zoneReference_Icontains: "Mont"){
    edges{
      node{
        areaReference
        areaRowMaxSize
        areaColumnMaxSize
      }
    }
  }
}
```