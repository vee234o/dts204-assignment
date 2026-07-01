# How to Download the Dataset

1. Go to https://www.kaggle.com/datasets/harlfoxem/housesalesprediction
2. Click **Download** (you need a free Kaggle account)
3. Unzip and place `kc_house_data.csv` in the root of this repo

## Or via Kaggle CLI

```bash
pip install kaggle
kaggle datasets download -d harlfoxem/housesalesprediction
unzip housesalesprediction.zip
```

Make sure your `~/.kaggle/kaggle.json` API key is set up first.
See: https://www.kaggle.com/docs/api
