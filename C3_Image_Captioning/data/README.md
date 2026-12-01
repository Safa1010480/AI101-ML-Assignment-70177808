# C3 Dataset – Flickr8k

The dataset is **not** included in this repository.

Source: Kaggle – adityajn105/flickr8k
https://www.kaggle.com/datasets/adityajn105/flickr8k

Size: 8,091 images with 5 captions each (40,455 captions).

How to get it: the notebook downloads it automatically in Google Colab:

    import kagglehub
    kagglehub.dataset_download("adityajn105/flickr8k")

How to run: open `C3_notebook.ipynb` in Google Colab and select a GPU runtime
(Runtime → Change runtime type → T4 GPU). Cached image features and model
checkpoints are written to Google Drive (`MyDrive/C3_Image_Captioning`) and are
not included in this repository because of their size.

Citation: M. Hodosh, P. Young and J. Hockenmaier, "Framing Image Description as a
Ranking Task: Data, Models and Evaluation Metrics," Journal of Artificial
Intelligence Research, vol. 47, pp. 853–899, 2013.
