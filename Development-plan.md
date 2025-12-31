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

# Longer-term ideas
* Ai wrapper
* Reverse engineer existing dashboards