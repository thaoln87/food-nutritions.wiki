# Food feature

## Create
![New food](https://github.com/thaoln87/food-nutritions/blob/master/wiki_images/newFood.JPG)

**Note: we have not implemented add food to diary feature yet**

`Food` table:
* id: increment
* name
* brand_id: foreign
* description
* image
* serving_size
* serving_per_container
* calories (calculated field, can be input)
* total_fat (calculated field, can be input)
* saturated (unhealthy)
* polyunsaturated (healthy)
* monounsaturated (healthy)
* trans (unhealthy)
* cholesterol
* sodium
* potassium
* total_carbs (calculated field, can be input)
* dietary_fiber
* sugars
* protein
* vitamin_a
* vitamin_c
* calcium
* iron
* guaranteed
* published
* enabled

`Brand` table:
* id
* name

## Search

![Search food page](https://github.com/thaoln87/food-nutritions/blob/master/wiki_images/searchFood.JPG)