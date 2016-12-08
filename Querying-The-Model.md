Now you would like to ask the model. By giving it a song, what would the model predict? The song used for prediction has to go through the whole pipeline.

The merge model, saved its architecture into a json file. This happened in the following part of the `prototype_merged.py`

```python
json_string = final_model.to_json()
with open("model_architecture/merged_model_architecture.json","w") as f:
    f.write(json.dumps(json_string, sort_keys=True,indent=4, separators=(',', ': ')))
```

The trained weights should be saved in the following hdf5 file:

    model_weights/merged_model_weights.hdf5

So what we have to do to query the model are:

1. extract the features from the song
2. load the model architecture
3. load the model weights
4. get some prediction

For this purpose, we use the script `querying_genre.py`. Make sure the right architecture is loaded:
```python
json_string = json.load(open("model_architecture/merged_model_architecture.json","r"))
````
Using tensorflow as the backend at this step I had an error of unknown source:
```
File "./querying_genre.py", line 65, in <module>
     model = model_from_json(json_string)
   File "/usr/local/lib/python3.5/site-packages/keras/models.py", line 209, in model_from_json
     return layer_from_config(config, custom_objects=custom_objects)
   File "/usr/local/lib/python3.5/site-packages/keras/utils/layer_utils.py", line 34, in layer_from_config
     return layer_class.from_config(config['config'])
   File "/usr/local/lib/python3.5/site-packages/keras/models.py", line 1052, in from_config
     merge = Merge.from_config(first_layer_config)
   File "/usr/local/lib/python3.5/site-packages/keras/engine/topology.py", line 1467, in from_config
     output_mask_type = config.pop('output_mask_type')
 KeyError: 'output_mask_type'
```
We load the weights we obtained in the training with:
```python
    model.load_weights("model_weights/merged_model_weights.hdf5")
```
###An example
We call
```shell
getGenreFromYoutube.sh https://www.youtube.com/watch?v=VDvr08sCPOc
```

An example of the output would be something like:

```
Detected rock hiphop hiphop hiphop rock hiphop rock hiphop hiphop rock 
The song is 60.0 % hiphop
```
What does this mean? The song is split into 30 seconds chunks. The model predicts a genre for each chunk which are then averaged.