This is an incomplete standard for recipes.

Follow the discussion for this standard: [#20 Recipe Standard](https://github.com/justintadlock/content-type-standards/issues/20).

## Post Types

* `recipe`

## Taxonomies

### Category

This is a general-purpose, hierarchical taxonomy for recipes.

* Taxonomy name: `recipe_category`

### Cuisine

This is a taxonomy to describe what type of dish the recipe is (Korean, Mexican, Greek, etc.).

* Taxonomy name: `recipe_cuisine`

### Cooking Method

Method used for cooking the dish (fried, baked, etc.).

* Taxonomy name: `recipe_cooking_method`

### Ingredient

This is a taxonomy to handle the ingredients in the recipe.

* Taxonomy name: `recipe_ingredient`

## Metadata

Note that all metadata doesn't necessarily have to be used by all plugins. This is simply a standard so that plugin authors will know exactly how to name and format their metadata.

### Prep Time

How long it takes to prepare the dish (not including cook time). Data should be saved in minutes??

* Meta key: `_recipe_prep_time`
* Meta value: `45` (integer)

### Cook Time

How long it takes to cook the dish (not including prep time). Data should be saved in minutes??

* Meta key: `_recipe_cook_time`
* Meta value: `45` (integer)

### Yield

How much the final recipe yields. This can be number of servings or number of people served.

* Meta key: `_recipe_yield`
* Meta value: `5 servings` (text string)

### Serving Size

How much of the dish is considered a serving size.

* Meta key: `_recipe_serving_size`
* Meta value: `2 pieces` (text string)

### Calories

How many calories a recipe serving has.

* Meta key: `_recipe_calories`
* Meta value `500` (integer)

### Carbohydrates

How many grams of carbs a recipe has.

* Meta key: `_recipe_carbohydrates`
* Meta value: `30` (integer)

### Protein

How many grams of protein a recipe has.

* Meta key: `_recipe_protein`
* Meta value: `10` (integer)

### Fat

How many grams of fat a recipe has.

* Meta key: `_recipe_fat`
* Meta value: `10` (integer)

### Saturated Fat

How many grams of saturated fat a recipe has.

* Meta key: `_recipe_saturated_fat`
* Meta key: `10` (integer)

### Unsaturated Fat

How many grams of unsaturated fat a recipe has.

* Meta key: `_recipe_unsaturated_fat`
* Meta value: `10` (integer)

### Trans Fat

How many grams of trans fatty acids a recipe has.

* Meta key: `_recipe_trans_fat`
* Meta value: `10` (integer)

### Cholesterol

How many milligrams of cholesterol a recipe has.

* Meta key: `_recipe_cholesterol`
* Meta value: `100` (integer)

### Fiber

How many grams of fiber a recipe has.

* Meta key: `_recipe_fiber`
* Meta value: `10` (integer)

### Sodium

How many milligrams of sodium a recipe has.

* Meta key: `_recipe_sodium`
* Meta value: `100` (integer)

### Sugar

How many grams of sugar a recipe has.

* Meta key: `_recipe_sugar`
* Meta value: `10` (integer)

## Other Data

### Recipe Name

The name of the recipe should be saved in the standard `post_title` field.

### Recipe Instructions

The instructions for carrying out the recipe should be saved in the standard `post_content` field.

### Recipe Image

An image representing the recipe should be saved as the standard "featured image".