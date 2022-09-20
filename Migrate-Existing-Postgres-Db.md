Note: This guide shows how to migrate an existing Posgres database, however, a similar process can be used to migrate data from any existing database.

## Preflight checks.

1. Ensure the Postgres database has the uuid-ossp mudule. Use this sql statement:
```Python
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
```
2. Add a temporary table called 'collections'. This is where&mdash;if and when&mdash;you need to create a new collection node, you will have a holding place for it. The table will have the common node columns: id:UUID, parent_id:UUID, type::VARCHAR, document::JSONB, attributes::JSONB, and created_at::TIMESTAMP. Additionally, assign a default value and primary key to the id column so that it will be possible to manually add data via the PgAdmin4 interface. While we're at it, also create the view.

```Python
-- create the table
CREATE TABLE IF NOT EXISTS collection (id UUID PRIMARY KEY DEFAULT uuid_generate_v4());
ALTER TABLE collection ADD COLUMN IF NOT EXISTS parent_id UUID;
ALTER TABLE collection ADD COLUMN IF NOT EXISTS type VARCHAR;
ALTER TABLE collection ADD COLUMN IF NOT EXISTS document JSONB;
ALTER TABLE collection ADD COLUMN IF NOT EXISTS attributes JSONB;
ALTER TABLE collection ADD COLUMN IF NOT EXISTS created_at TIMESTAMP;
-- create the view
CREATE View n_collection AS
SELECT * from collection;
```
### Thinking about the data

When migrating data we will be creating Nodes and Edges.

First we will create views of all so-called 'base-tables'. These are our nodes. We should be aware of three types of nodes. Those general nodes that contain data other than images and files. And two types of special nodes: Image and File nodes. Nodes will have these columns: id, parent_id, type, document, attributes, created_at.

Edges are the relationships between nodes. In your relational database, they are one-to-many relationships and many-to-many relationships. We will create views of all the so-called 'join-tables' which we will call edges. Edge views will have these columns: from_id::UUID, to_id::UUID, attributes::JSONB.

### Using Views

We will Postgres views to pull together the data in a consistent, manageable format. The view will let us easily review how we've pulled together the data and make adjustments before upserting the the SodaValut api. Also, by using a view, we can make the data columns consistent which will have flawless success when uploading the data.

These views (with slight modifications) can be used by a custom app if you have particular needs to synchronize local data with the SodaVault cloud.

### View naming conventions

However, using a consistent naming convention for views will help keep your work organized and greatly assist with upserting the nodes and edges. The SodaVault api checks referential integrity so node ids need to exist prior to upserting the edge relationships.

We use `n_<table>` for nodes, `img_<table>` for image nodes, `file_<table>` for file nodes and `e_<table>` for edges.

### Special awareness for some fields

`attributes` should be used to add information to edges. In fact, later when you query the SodaVault api, attributes will resolve as an object on edges. So make sure that you are only using the attributes field to define objects on edges.

`created_at` can be ommitted, and if so, SodaVault will assign the current timestamp when you upload data.

## Prepare the base-tables (w/o images or files).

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
CREATE VIEW n_blogapp_post AS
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
CREATE VIEW n_blogapp_post AS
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
     JOIN blogapp_book book ON t.book_id = book.id
     JOIN blogapp_localbusiness bus ON t.local_business_id = bus.id
     JOIN blogapp_movie movie ON t.movie_id = movie.id
     JOIN blogapp_recipe recipe ON t.recipe_id = recipe.id;
```
The following is a typical working example with the node view constructor at the top and the edge view constructor at the bottom. By selectively commenting sections of the sql, parts can be tested then committed.
```Python
-- create view n_location_websites as
select
	t.uuid AS id,
	NULL::UUID as parent_id,
	'location' as type,
	json_build_object(
		'type'::text, 'website',
		'name', t.name, 'domain', t.domain, 'website', t.website
		) as document,
	NULL::JSONB as attributes
from contactapp_location as t;

-- CREATE VIEW e_website_post AS
-- SELECT f.uuid as from_id, t.uuid as to_id, NULL as attributes
-- FROM blogapp_post_websites as j
-- join contactapp_location as f on f.id = j.website_id
-- join blogapp_post as t on t.id = j.post_id;
```
5. Now is a good time to double-check the views and make sure they are returning the correct value for 'id', 'parent_id', 'type', 'document', 'attributes', and 'created_at'.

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
