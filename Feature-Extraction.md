Now we will do feature extraction with `sonic-annotator`. First we convert the audio files into CSV files with features, then convert the CSV files into Numpy arrays and serialize them with pickle.

The python script ``extract_features.py`` will be used here.

```shell
python extract_features.py <path to dataset or single file>
```
After running that script, you will realize a bunch of csv files in your dataset. It may take a while for this process to finish.
Now convert them into numpy arrays and pickle them, so you can reuse them. For this we will turn to ``parse_features.py``. The used method is ``build_vectors``

```python
build_vectors(folder_path,keyword,lower_limit)
```
* folder_path: string for path of dataset
* keyword: string for keyword of feature e.g. "spectral-contrast_peaks". This will be used to match the csv file output by sonic-annotator
* lower_limit: integer for the index of column of the csv file to use. The first column is a timestamp. Sometimes, we do not want this in our array.

For our example:

```python
build_vectors(folder_path="dataset/my_data_set",keyword="spectral-contrast_peaks",lower_limit=1)
build_vectors(folder_path="dataset/my_data_set",keyword="mfcc_coefficients",lower_limit=1)
```
As before pass the path to the dataset.

```shell
python parse_features.py <path to dataset>
```

If you check the folder pickled_vectors you should have your pickled vectors saved there.
If it is empty, you probably messed up something. Call the ambulance.
