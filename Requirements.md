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

```php
php artisan make:migration:schema create_foods_table --schema="name:string, brand_id:integer:unsigned:foreign, description:text, image:string, serving:string, serving_per_container:integer, calories:integer, total_fat:integer, saturated:integer, polyunsaturated:integer, monounsaturated:integer, trans:integer, cholesterol:integer, sodium:integer, potassium:integer, total_carbs:integer, dietary_fiber:integer, sugar:integer, protein:integer, vitamin_a:integer, vitamin_c:integer, calcium:integer, iron:integer, guaranteed:boolean:default(false),published:boolean:default(false), enabled:boolean:default(true)"

```

`Brand` table:
* id
* name

```php
php artisan make:migration:schema create_brands_table --schema="name:string"
```

## Search

![Search food page](https://github.com/thaoln87/food-nutritions/blob/master/wiki_images/searchFood.JPG)