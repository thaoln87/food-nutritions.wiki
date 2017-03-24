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
* serving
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
php artisan make:migration:schema create_foods_table --schema="name:string, brand_id:integer:nullable:unsigned:foreign, description:text:nullable, image:string:nullable, serving:string, serving_per_container:integer, calories:integer:default(0), total_fat:integer:default(0), saturated:integer:default(0), polyunsaturated:integer:default(0), monounsaturated:integer:default(0), trans:integer:default(0), cholesterol:integer:default(0), sodium:integer:default(0), potassium:integer:default(0), total_carbs:integer:default(0), dietary_fiber:integer:default(0), sugar:integer:default(0), protein:integer:default(0), vitamin_a:integer:default(0), vitamin_c:integer:default(0), calcium:integer:default(0), iron:integer:default(0), guaranteed:boolean:default(false),published:boolean:default(false), enabled:boolean:default(true)"

```

> **Rules:**
> * serving:
>    * serving is `100 abc` -> list options is [`100 abc`, `1 abc`]
>    * serving is `250 abc` (> 100) -> list options is [`250 abc`, `100 abc`, `1 abc`]
>    * serving is `1/2 abc` (< 1) -> list options is [`1/2 abc`, `1 abc`]
> * enabled: cannot view/search food if it is disabled
> * guaranteed: need to define the rules so that a food can be set to "guaranteed"
> * published: if it's not published, only creating user and admin can see


`Brand` table:
* id
* name

```php
php artisan make:migration:schema create_brands_table --schema="name:string"
```

## Search

![Search food page](https://github.com/thaoln87/food-nutritions/blob/master/wiki_images/searchFood.JPG)