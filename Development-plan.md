# Add tests
* Raise codecov percent to 100%: https://app.codecov.io/github/Russell-Shean/powerbpy
* Add additional checks for incorrect values 
  * Do page_ids, and datasets exist?
  * Do file paths have characters that aren't allowed in file paths?
  * Type checks: strings should be strings and lists should be lists
* Change default values and pass different combinations of arguments
* Check that the dashboard actually worked not just that the python code didn't return any errors
  * Maybe run Power BI on a windows runner and then screenshot the result and compare to a standard image?
  * Check that the json files match a standard? 

# Find additional dashboards to recreate
* Wow: https://workout-wednesday.com/power-bi-challenges/
* Fabric Gallery: https://community.fabric.microsoft.com/t5/Galleries/ct-p/PBI_Comm_Galleries

# New features
* add_shape()
* add_image()
* add text_allignment option to add_text_box()
* add_deneb_chart()
* add a parse_html argument to add_text_box() to allow the user to pass the following html tags: `<br>`, `<p>`, `<strong>`, `<em>`, `<url>`
  * Maybe also `<li>`, `<ul>`, `<ol>`
  * OR make a text runs argument: dictionary with: 1. size, 2. embellishment, 3. new lines, 4. urls
* add_html()

# Longer-term ideas
* Ai wrapper
* Reverse engineer existing dashboards