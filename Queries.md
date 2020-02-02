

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
query profiles{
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
            "expEarned": 0,
            "isDead": false,
            "life": 100,
            "actualPosition": [
              2,
              1
            ],
            "actualZone": {
              "zoneReference": "Montanha"
            },
            "actualArea": {
              "areaReference": "Montanha 1",
              "areaRowMaxSize": 5,
              "areaColumnMaxSize": 5
            },
            "bag": {
              "edges": [
                {
                  "node": {
                    "item": {
                      "name": "Silvertape"
                    },
                    "stock": 13
                  }
                }
              ]
            }
          }
        },
        {
          "node": {
            "id": "UHJvZmlsZVR5cGU6Mg==",
            "discordId": "baz",
            "expEarned": 0,
            "isDead": false,
            "life": 100,
            "actualPosition": null,
            "actualZone": null,
            "actualArea": null,
            "bag": {
              "edges": [
                {
                  "node": {
                    "item": {
                      "name": "Silvertape"
                    },
                    "stock": 16
                  }
                }
              ]
            }
          }
        },
        {
          "node": {
            "id": "UHJvZmlsZVR5cGU6Mw==",
            "discordId": "spam",
            "expEarned": 0,
            "isDead": false,
            "life": 100,
            "actualPosition": null,
            "actualZone": null,
            "actualArea": null,
            "bag": {
              "edges": []
            }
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
query itens{
  items{
    edges{
      node{
        name
        description
        weight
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
            "name": "Água limpa",
            "description": "Potável - Usada para fabricação de remédios",
            "weight": 1
          }
        },
        {
          "node": {
            "name": "Alumínio",
            "description": "Minério bruto - usado para reparos",
            "weight": 5
          }
        },
        {
          "node": {
            "name": "Carvão",
            "description": "Minério - usado em fogueiras para asar animais de caça e peixes",
            "weight": 1
          }
        },
        {
          "node": {
            "name": "Cipó",
            "description": "Item para construção da bancada de trabalho, armadilhas, lanças e reparos no compartimento de carga",
            "weight": 1
          }
        },
        {
          "node": {
            "name": "Cipó Resistente",
            "description": "Item para construção de armadilhas, lanças são 15% melhores, serve para reparos no compartimento de carga",
            "weight": 2
          }
        },
        {
          "node": {
            "name": "Cobre",
            "description": "Minério bruto - usado para reparos e construção",
            "weight": 5
          }
        },
        {
          "node": {
            "name": "Estanho",
            "description": "Minério bruto - usado para reparos e construção",
            "weight": 5
          }
        },
        {
          "node": {
            "name": "Ferro",
            "description": "Minério bruto - usado para reparos e construção",
            "weight": 5
          }
        },
        {
          "node": {
            "name": "Madeira",
            "description": "Item para construção da bancada de trabalho, armadilhas, lanças e escudos",
            "weight": 3
          }
        },
        {
          "node": {
            "name": "Ouro",
            "description": "Minério bruto - usado para reparos e construção",
            "weight": 5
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