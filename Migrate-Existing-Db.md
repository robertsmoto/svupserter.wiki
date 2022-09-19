# How to migrate an existing database.

## Summary
This documents how to migrate an existing Postgres database to SodaVault.

## Prepare the Postgres base-tables.

1. Ensure the Postgres database has the uuid-ossp mudule. Use this sql statement:
```txt
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
```
2. Add UUID column to all base tables. It is a good idea to add the default statement to the new column. A base table loosely-defined as a table that is joined by another table. Think: many-to-many relationships. The base tables vs the join table.
```txt
ALTER TABLE <your_table_name>
ADD COLUMN IF NOT EXISTS uuid UUID
DEFAULT uuid_generate_v4();
```
3. Populate the uuid field with new uuid values.<br>
```txt
UPDATE <your_table_name>
SET uuid = uuid_generate_v4()
WHERE uuid IS NULL;
```
4. Create views for all base table that return the columns: 'id'::UUID, 'parent_id'::UUID, 'type'::VARCHAR, 'created_at'::DATE, 'attributes'::JSONB, 'document'::JSONB.
Note that attributes should be used to provide additional information on edges either one-to-many or many-to-many relationships. Also think about how you will standardize 'type'. This should be used in your app as a constant or enum.
Here is an example of a view created from a simple table:
```
SELECT
  t.uuid AS id,
  t.pid as parent_id,
  lower(t.post_type::text) AS type,
  NULL::text AS attributes,
  t.date_published AS created_at,
  json_build_object('name', t.name, 'excerpt', t.excerpt, 'body', t.body) AS document
FROM blogapp_post t;
```
Here is a more complex example that had a number of one-to-one relationships that have been resolved as independent json objects nested inside of 'document':
```
SELECT
  t.uuid AS id,
  t.parent_id,
  lower(t.post_type::text) AS type,
  NULL::text AS attributes,
  t.date_published AS created_at,
  json_build_object(
    'slug', t.slug, 'title', t.title, 'excerpt', t.excerpt, 'body', t.body, 'status', t.status, 'keywords', t.kwd_list, 'footer', t.footer,
    'menu', json_build_object(
      'position', t.menu_order, 'isFeatured', t.is_featured, 'isPrimary', t.is_primary,
      'isSecondary', t.is_secondary, 'isTertiary', t.is_tertiary),
    'bookReview', json_build_object(
      'title', book.title, 'isbn', book.isbn, 'author', book.author, 'authorUrl', book.author_url, 'bookUrl', book.url_book,
      'language', book.language, 'cost', book.cost),
    'localBusiness', json_build_object('type', bus.bus_type, 'name', bus.name, 'phone', bus.phone, 'website', bus.website,
      'mapLink', bus.map_link, 'latitude', bus.latitude, 'longitude', bus.longitude, 
      'address', json_build_object('street', bus.address_street, 'city', bus.address_city, 'state', bus.address_state,
        'zipcode', bus.address_zipcode, 'country', bus.address_country),
      'restaurant', json_build_object('type', bus.restaurant_type, 'menu', bus.restaurant_menu,
        'cuisine', bus.restaurant_cuisine, 'reservations', bus.restaurant_reservations), 'priceRange', bus.price_range),
    'movieReview', json_build_object('title', movie.title, 'url', movie.url_item, 'language', movie.language),
    'recipe', json_build_object('name', recipe.name, 'prepTime', recipe.prep_time, 'cookTime', recipe.cook_time,
      'instructions', recipe.instructions, 'cookingMethod', recipe.cooking_method, 'category', recipe.category,
      'cuisine', recipe.cuisine, 'suitable', recipe.suitable, 
      'yield', json_build_object('quantity', recipe.recipe_yield_qnty, 'description', recipe.recipe_yield_description,
        'notes', recipe.recipe_yield_notes),
      'nutrition', json_build_object('servings', recipe.nutr_serving, 'calories', recipe.nutr_calories,
        'carbohydrates', recipe.nutr_carbs, 'cholesterol', recipe.nutr_choles, 'fiber', recipe.nutr_fiber,
        'protein', recipe.nutr_protein, 'sodium', recipe.nutr_sodium, 'sugar', recipe.nutr_sugar, 'fat', recipe.nutr_fat,
        'fatSaturated', recipe.nutr_sat_fat, 'fatTrans', recipe.nutr_trans_fat, 'fatUnsaturated', recipe.nutr_unsat_fat))) AS document
   FROM blogapp_post t
     LEFT JOIN blogapp_book book ON t.book_id = book.id
     LEFT JOIN blogapp_localbusiness bus ON t.local_business_id = bus.id
     LEFT JOIN blogapp_movie movie ON t.movie_id = movie.id
     LEFT JOIN blogapp_recipe recipe ON t.recipe_id = recipe.id;
```
5. Double-check the views and make sure they are returning the correct value for 'id', 'parent_id', 'type', 'attributes', 'created_at' and 'document'.

## Upsert Postgres base tables to SodaVault.

6. After double-checking all of the views, you will need to upsert the data to SodaVault. We will worry about the edge data in the next step. For now let's upsert the data from the base table views.


