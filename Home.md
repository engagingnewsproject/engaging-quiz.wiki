Welcome to the engaging-quiz wiki!

# Troubleshooting

## Embed quizes are showing 404 (or other) errors

### Reason:
- Multiple versions of the plugin are installed (ex. `/plugins/enp-quiz/` and `/plugins/engaging-quiz/`)
  - Solution 01: 
    - > Delete the `/plugins/engaging-quiz/` plugin.
  - Solution 02: 
    - > Check the quiz related files that get created in the directory root (`public/enp-quiz-database-config.php`) and `wp-content` folder (`wp-content/enp-quiz-config.php`). There may be duplicates or incorrect paths. Compare with your file structure to make sure the paths are correct. 
    - > If they’re messed up, use one of the staging or dev sites as an example for the file paths that need updating. The `.htaccess`  file can sometimes be an issue there as well.

# Look at the data:

http://data.mediaengagement.org/quiz-creator/#/sites