# Format of the data
Each video is stored in a folder named after the video and containing png files (the frames) and an optional .json file with the same name as the video (existing annotations for the video).

In summary:
* Each video is stored as a folder `video_name`
* The folder contains a series of png files with the frame number as name e.g. `00001.png`.
* Optionally you can provide initial values for the annotations using a `video_name.json` file in the `video_name` folder. 

## Format of the `.json` annotation file:
```json
{
    'video_id': 'video_name',
    'state': 'todo',
    'emotion': 'emotion_label',
    'frames': {
        'frame_number': {
          'valence': val_valence,
          'arousal': val_arousal
        },
        '2': {
          'valence': val_valence,
          'arousal': val_arousal
        },
        ...

        'NNN': {
          'valence': val_valence,
          'arousal': val_arousal
        }
    }
}
```

# Setting up the app to annotate the data

In the `annotator/static` folder you will find a `data` folder.
Simply put your data in that folder.

You should have a tree as such:

```
root
. annotator
..    static/
...       data/
....          video1/
.....             frame1.png ...
.....             frameN.png
.....             [optional: video1.json]

....          video2/
.....             frame1.png ...
.....             frameN.png
.....             [optional: video2.json]
```
etc

## Next
[Deploy the annotation tool](https://github.com/JeanKossaifi/valence_arousal_annotator/wiki/deploy)
