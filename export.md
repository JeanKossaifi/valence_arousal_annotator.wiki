# To save the database:

## Saving the whole database using mongo:
To save the db in a file 
``` bash
mongoexport -d annotations -c annotation -o '/data/savefile.json'
```
(here we are saving the collection annotation from the database annotations)

To import back:
``` bash
mongoimport -d annotations -c annotations --file '/data/savefile.json'
```

## Exporting the annotations from a given annotator to json files:
```
python manage.py save_annotations /path/to/save/folder annotator_username
`