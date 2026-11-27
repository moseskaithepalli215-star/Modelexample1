# Training notes

- Source file supplied: `mnist_test.csv`
- Detected shape: 10,000 rows × 785 columns.
- Column layout: `label` plus 784 pixel columns (28 × 28 image).
- Label distribution: {"0": 980, "1": 1135, "2": 1032, "3": 1010, "4": 982, "5": 892, "6": 958, "7": 1028, "8": 974, "9": 1009}
- Split: 8,500 rows for fitting and 1,500 rows for validation (stratified, fixed random seed).
- Model: scikit-learn `MLPClassifier(hidden_layer_sizes=(128,), activation='relu', solver='adam')`.
- Validation accuracy on the held-out portion of this supplied CSV: **95.27%**.

## Important dataset note
The supplied filename says `mnist_test.csv`, which conventionally denotes a test split. Since no separate training CSV was supplied, this project uses the supplied labeled rows as the available fitting/validation dataset. Therefore the validation score above is an internal split score for this project, not an official MNIST benchmark score. For a proper experiment, train on the official MNIST training split and evaluate once on the untouched official test split.

The exported weights are embedded in `assets/model.json`; the website does not need to load the CSV at runtime.
