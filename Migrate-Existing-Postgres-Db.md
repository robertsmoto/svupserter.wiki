Note: This guide shows how to migrate an existing Posgres database, however, a similar process can be used to migrate data from any existing database.

## Prepare the base-tables (w/o images or files).

1. Ensure the Postgres database has the uuid-ossp mudule. Use this sql statement:
```Python
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
```
2. Add a UUID column to all base tables. It is a good idea to add the default statement to the new column. A base table is loosely-defined as a table that is not a join table. Think: many-to-many relationships. The base tables vs the join table. Add a UUID column to the base tables.

```Python
ALTER TABLE <your_table_name>
ADD COLUMN IF NOT EXISTS uuid UUID
DEFAULT uuid_generate_v4();
```
3. Populate the uuid field with new uuid values.<br>
```Python
UPDATE <your_table_name>
SET uuid = uuid_generate_v4()
WHERE uuid IS NULL;
```
4. Create views for all base table that return the columns: 'id'::UUID, 'parent_id'::UUID, 'type'::VARCHAR, 'created_at'::DATE, 'attributes'::JSONB, 'document'::JSONB.

This data will be upserted to the graph nodes. Note that attributes should be used to provide additional information on edges either one-to-many or many-to-many relationships. Also think about how you will standardize 'type'. This should be used in your app as a constant or enum. You can think of the 'type' field in the SoadaVault api more or less like a tables in a relational database. 'Type' is the most broad collection of nodes.

For organization, we use v_<view> as a naming convention for base-tables and vj_<view> for join-tables. Naming view-tables and join-tables differently helps to keep the tables organized and makes things easier when it's time to upsert the data.

For now, ignore tables that contain *images* or *files*. We will work with tables that contain images and files in the next steps.

Here is an example of a view created from a simple table:
```python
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
```Python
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
5. Now is a good time to double-check the views and make sure they are returning the correct value for 'id', 'parent_id', 'type', 'attributes', 'created_at' and 'document'.

## Prepare the base-tables (w/ images).

## Prepare the base-tables (w/ files).

## Prepare the join-tables.

6. Similarly to the base-tables, now create views for each join table. This data will be upserted to the graph edges. The views should return the following columns: from_id::UUID, to_id::UUID, attributes::JSONB. And that's it. Since the base tables already have static UUID columns we just need to create the joins in the new views. As a naming convention we use v_<view> to denote the base-table views and vj_<view> to denote the join tables. This is helpful in keeping things organized when we finally upsert the data. The node ids have to be uploaded prior to the join table ids. In the background referential integrity is performed to see if existing ids exist before creating joins.

Here is a view created from a join table:
```Python
xx
```

xx. After double-checking all of the views, you will need to upsert the data to SodaVault. This repo contains the Python code needed to upsert 

## Upsert Postgres base tables to SodaVault.
