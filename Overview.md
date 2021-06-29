The Family Recipe Book plugin introduces the following features.

**These features are defined in the family-recipe-book-admin class.**

## Custom Post Type
Name: `family_recipe_book`

## Custom Taxonomies
Name: `recipe_creator`
Nice name: Creator

Name: `meal`
Nice name: Meal Type

Name: `cuisine_type`
Nice name: Cuisine

**These features are defines in Advanced Custom Fields.**

## Ingredients
The fields relating to the ingredients for a recipe. Ingredients are divided into groups based on the recipe part they're for and contain:

* ingredient (string)
* quantity (integer)
* measurement (select).

Measurement select contains:

* teaspoons
* tablespoons
* cups
* ml
* litres
* grams
* kg
* oz
* fl.oz
* lbs
* tins
* whole
* drops
* sticks
* pinch

## Instructions
The fields relating to recipe instructions. Instructions are divided into groups based on the recipe part they're for and contain a list of numbered steps (ACF repeater).

## Recipe Details
Additional details relating to each recipe:

* Serves (string)
* Prep time (number)
* Prep timescale (select)
  * mins
  * hours
  * days
* Cook time (number)
* Cook timescale (select)
  * mins
  * hours
  * days
* Total time (number)
* Total timescale (select)
  * mins
  * hours
  * days
* Difficulty (select)
  * Easy
  * Medium
  * Difficult
  * Masterchef

## Video
A video for the recipe along with any related data.

* Name
* URL
* Description
* Thumbnail
* Upload date

## Nutrition Information (OPTIONAL)
Additional nutritional information for each recipe.

* Calories
* Carbohydrates
* Fats
* Proteins
* Fibre