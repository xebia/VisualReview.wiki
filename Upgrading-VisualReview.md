To upgrade VisualReview, please follow these steps:

- Stop the currenctly running VisualReview server
- *Make a backup copy of the database file and the screenshots directory configured in config.edn.*
- Extract the new VisualReview version to a new directory
- Copy the config.edn file to the new directory
- If the screenshots directory is inside the directory of the previous version, move it to the new version's directory
- Move the database file from the old directory to the new one. 
- Start the new VisualReview server version. 
- Delete the directory containing the previous version of VisualReview.

During startup, the new VisualReview server might upgrade the database's data structure to accommodate the new version's features or to fix some bugs. If something goes wrong during this process, make sure you have access to your database backup to prevent data-loss.

