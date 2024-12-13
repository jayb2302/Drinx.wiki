=== Auto-Tagging Feature ===

==== What It Does ====
The auto-tagging feature automatically assigns tags to cocktail recipes based on their ingredients. This ensures consistent and meaningful tagging without requiring users to select tags manually.

* Every ingredient in the database is linked to a tag.
* When a user adds a cocktail recipe, the system checks the ingredients and applies the appropriate tags automatically.
* If a user adds a new ingredient that isn’t already in the database, it is assigned the "Uncategorized" tag. This new ingredient appears in the admin dashboard, where an admin can review and assign it to the correct tag.

This prevents users from applying arbitrary tags and maintains an organized tagging process.

==== How It Works ====

===== Adding a New Ingredient =====
When a user adds an ingredient:
# The system checks if the ingredient already exists in the database.
# If the ingredient doesn’t exist:
## It is added to the `ingredients` table.
## It is tagged as "Uncategorized" using the `AddIngredientWithDefaultTag` procedure.
# If the ingredient exists but lacks a tag, the "Uncategorized" tag is added to it.

'''Procedure: AddIngredientWithDefaultTag'''
<pre>
DELIMITER $$
CREATE PROCEDURE `AddIngredientWithDefaultTag`(IN ingredientName VARCHAR(100))
BEGIN
    DECLARE existingIngredientId INT;

    SELECT ingredient_id INTO existingIngredientId
    FROM ingredients
    WHERE name = ingredientName;

    IF existingIngredientId IS NULL THEN
        INSERT INTO ingredients (name) VALUES (ingredientName);
        SET existingIngredientId = LAST_INSERT_ID();

        INSERT INTO ingredient_tags (ingredient_id, tag_id)
        SELECT existingIngredientId, tag_id
        FROM tags
        WHERE name = 'Uncategorized';
    ELSE
        INSERT INTO ingredient_tags (ingredient_id, tag_id)
        SELECT existingIngredientId, tag_id
        FROM tags
        WHERE name = 'Uncategorized'
        AND NOT EXISTS (
            SELECT 1
            FROM ingredient_tags it
            WHERE it.ingredient_id = existingIngredientId
            AND it.tag_id = (SELECT tag_id FROM tags WHERE name = 'Uncategorized')
        );
    END IF;
END$$
DELIMITER ;
</pre>

The procedure takes a single input `ingredient_name` and begins by declaring a variable `existingIngredientId`that stores the ID if it already exist in the table. It then tries to retrieve the ID of the ingredient with the specified name and stores it in the `existingIngredientId` varible.

If the ingredient does not already exist (i.e., existingIngredientId is NULL), the procedure inserts the new ingredient into the `ingredients`table and gets the newly generated `ingredient_id` using the `LAST_INSERT_ID()`function. Then inserts a record into the `ingredient_tags` table to assign the new ingredient with the 'Uncategorized' tag.

If the ingredient already exists, the procedure checks wheter the imgrediemt is already associated with the 'Uncategorized' tag. If it doesn't exist, the procedure inserts a new record into the `ingredient_tags`table to create tis association.

Using the `DELIMITER $$`and `Delimiter ;`statements is neccesary to change the default statement delimiter in MySQL and allows the procedure definition to have multiple statements seperated by semicolons. Doing that we ensure that the whole procedure gets treated as a single executable unit.

===== Auto-Tagging Cocktails =====
When a cocktail recipe is created or updated:
# The system checks the ingredients in the recipe.
# Tags associated with the ingredients are automatically assigned to the cocktail.
# If the tag already exists for the cocktail, it is not added again.

'''Trigger: Auto-Tagging Cocktails'''
<pre>
BEGIN
    INSERT INTO trigger_debug (cocktail_id, tag_id, ingredient_id)
    SELECT NEW.cocktail_id, it.tag_id, NEW.ingredient_id
    FROM ingredient_tags it
    WHERE it.ingredient_id = NEW.ingredient_id;

    IF NOT EXISTS (
        SELECT 1
        FROM cocktail_tags
        WHERE cocktail_id = NEW.cocktail_id
          AND tag_id IN (
              SELECT tag_id
              FROM ingredient_tags
              WHERE ingredient_id = NEW.ingredient_id
          )
    ) THEN
        INSERT INTO cocktail_tags (cocktail_id, tag_id)
        SELECT NEW.cocktail_id, it.tag_id
        FROM ingredient_tags it
        WHERE it.ingredient_id = NEW.ingredient_id;
    END IF;
END
</pre>

The first action within the trigger is to insert a record into the `trigger_debug`table which we used to log the details of the execution. The `SELECT`statement  retrives the `tag_id` from the `ingredient_tags` table where the `ingredient_id` matches the `NEW.ingredient_id` That New keyword refers to the new row that is inserted or updated in the table that trigger is associated with.

Then we check if there is no existing record in the `cocktail_tags` table that matches the `NEW.cocktail_id`and any `tag_id` associated with the `NEW.ingredient_id`. We do that using an `IF NOT EXISTS` condition with a subquery. The subquery selects `tag_id`values from the `ingredient_tags` table where the `ingredient_id` matches the `NEW.ingredient_id`.

If there is no matching record found in the `cocktail_tags` table. the trigger proceeds to insert a new record into the `cocktail_tags` table. The `INSERT INTO cocktail_tags` statement inserts the `cocktail_id`and `tag_id`values, which are again obtained using a `SELECT`statement from the `ingredient_tags`table where the `ingredient_id` maches the `NEW.ingredient_id`.

The trigger ensures that whenever a specified event happens, the relevant `cocktail_id`and `tag_id`associations are logged and maintained int the `cocktai_tags`table, preventing any duplicate entries.

===== Removing the "Uncategorized" Tag =====
Once an admin assigns the correct tag to an ingredient:
# The "Uncategorized" tag is automatically removed from the ingredient.
# This keeps the database clean and avoids redundant tags.

'''Trigger: Remove "Uncategorized" Tag'''
<pre>
BEGIN
    IF EXISTS (
        SELECT 1
        FROM ingredient_tags
        WHERE ingredient_id = NEW.ingredient_id
          AND tag_id = (SELECT tag_id FROM tags WHERE name = 'Uncategorized')
    ) THEN
        DELETE FROM ingredient_tags
        WHERE ingredient_id = NEW.ingredient_id
          AND tag_id = (SELECT tag_id FROM tags WHERE name = 'Uncategorized');
    END IF;
END
</pre>

The trigger first checks if a specific condition is met using an `IF EXIST`statement. It checks whether there is a record in the `ingredient_tags`table where the `ingredient_id`matches `NEW.ingredient_id`and that the `tag_id`corresponds to the 'Uncategorized' 

The subquery retrieves the `tag_id`for the 'Uncategorized' tag. If the condition is met (i.e., such record exists), the trigger deletes the record from the `ingredient_tags`table. `DELETE FROM ingredient_tags` removes the record where `ingredient_id` matches `NEW.ingredient_id` and the `tag_id` is the one associated with the 'Uncategorized' tag.

The trigger ensures that whenever a tag is assigned to an ingredient, the 'Uncategorized' tag is remove to prevent dublicate or conflicting tags and maintining a clean and organized database. When the admin assigns a proper tag to an ingredient, the system automatically updates the records to reflect the change and removes the placeholder tag.

==== Why It Matters ====
The auto-tagging feature streamlines the process for both users and admins:
* Users can focus on creating recipes without worrying about tags.
* Tags stay consistent and meaningful since they are tied to ingredients.
* Admins can easily manage new ingredients and assign appropriate tags to keep the database organized.

By automating this process, the system ensures a cleaner, more reliable tagging experience for everyone.

== Something ==