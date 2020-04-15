# WEB UI.
1. Main page should display data for 10 random items from database. Data should include: Name, shortened description, thumbnail picture. Each item should be clickable, it should forward us to particular item page. It should have search line with searchsuggest. Also it should have Add Item button.
2. Item page should display all the data about item. It also should have buttons for Edit and Delete.
3. Add Item and Edit Item should be quite same pages.
4. Delete button should ask for confirmation.

# Search Bot.

# Editor Bot.

# Statistics page.

# Applied jobs.
## Cron Translator.
It tries to get objects which have empty (i.e. value is '') `russian_name` and `russian_description` fields from API every 10 seconds.
If it get objects it try to translate `name` and `description` fields of each object with 1 second interval.

This **works correctly** if a **translation** of these fields is **added** to the database **15 seconds** after adding an object with empty `name` or `description` fields.