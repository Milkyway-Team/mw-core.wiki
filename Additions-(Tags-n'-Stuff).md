
# TAGS

create:crushed_ores/*material*

forge:plates/reinforced/*material*

forge:plates/sturdy/*material*

mw_core:oil_sands

# MELTING RECIPE ADDITIONS



<details>
<summary>Click For Example</summary>


![Desktop Screenshot 2022 12 01 - 22 46 02 39](https://user-images.githubusercontent.com/99536749/205175135-d060eddb-fe4d-4bec-9923-581a1462eb6e.png)
```
{
  "type": "tconstruct:ore_melting",
  "rate": "metal",
  "ingredient": {
    "tag": "create:crushed_ores/iron"
  },
  "result": {
    "fluid": "tconstruct:molten_iron",
    "amount": 90
  },
  "temperature": 425,
  "time": 71,
  "byproducts": [
    {
      "fluid": "tconstruct:molten_nickel",
      "amount": 90
    }
  ]
}
```

</details>