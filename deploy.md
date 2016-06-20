# Setting up
Your data is now ready: you need to deploy the server.

## Decide on a secret key for the app
Update the `SECRET_KEY` in `./annotator/__init__.py`:
```python
app.config["SECRET_KEY"] = "your_secret_key"
```

## Initialise the database
You first need to initialise the database and create a user:

```
python manage.py init username password -a 1
```
the `-a 1` means that the user will have administration rights.

If you do not specify any parameters, a user `admin` with password `admin` and administration rights will be created.
```
python manage.py init
```

## If you add new videos in the `data` folder
If you add new data after the app has been initialise you need to tell the app to update the database:
```
python manage.py update_data
```


# Command-line administration of the app

## Add a new user with no administration rights
```
python manage.py new_user username password -a 0
```

## Add a new user with administration rights
```
python manage.py new_user username password -a 1
```


# Deploy in testing
To launch the server simply run:
```
python manage.py runserver
```
The app will be running and accessible at the ip of your server. If you are running it on your computer, you can access it through localhost. By default the app runs on port 555555: [localhost:55555/](localhost:55555/).

# Deploy in production: install tornado
By default the app comes with a debugging and testing server. However,  if you want to deploy the app in production you will want to install a more robust server.
The repository contains a simple script to deploy the application with tornado.
To install tornado, simply run
```
pip install tornado
```

You can then deploy the app using the script `deploy.py`:
```
python deploy.py
```
This will launch the server on port 555555 (edit the script to change).

## Next
[Use the annotation tool efficiently](https://github.com/JeanKossaifi/valence_arousal_annotator/wiki/use)

