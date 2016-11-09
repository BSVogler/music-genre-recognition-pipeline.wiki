Now you would like to ask the model. By giving it a song, what would the model predict? Firstly, the song which the model would need to predict, would have to go through the whole pipeline.

The merge model, saved it's architecture into a json file. This happened in the following part of the prototype_merged.py

```python
json_string = final_model.to_json()
with open("model_architecture/merged_model_architecture.json","w") as f:
    f.write(json.dumps(json_string, sort_keys=True,indent=4, separators=(',', ': ')))
```

The trained weights should be saved in the following hdf5 file:

    model_weights/merged_model_weights.hdf5

So what we have to do to query the model are:
  * extract the features from the song
  * load the model architecture
  * load the model weights
  * get some prediction


For this purpose, the script querying_genre.py is made. Make sure the right architecture is loaded:
```python
json_string = json.load(open("model_architecture/merged_model_architecture.json","r"))
````
And also the right weights:

    model.load_weights("model_weights/merged_model_weights.hdf5")

###An example
```shell
getGenreFromYoutube.sh https://www.youtube.com/watch?v=VDvr08sCPOc
```

An example of the output would be something like:

```
Detected rock hiphop hiphop hiphop rock hiphop rock hiphop hiphop rock 
The song is 60.0 % hiphop
```
What does this mean? The song is split into 30 seconds chunks. The model predicts a genre for each chunk which are then averaged.