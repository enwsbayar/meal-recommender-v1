# Meal Recommender v1

Choose the Turkish dishes you like and the app suggests five more, based on what people with a similar taste liked.

| Choose | Get five more |
|:---:|:---:|
| <img src="docs/pick.png" alt="A list of Turkish dishes with checkboxes"> | <img src="docs/result.png" alt="Five recommended dishes"> |

Three soups went in here. İskender, lahmacun and tiramisu came out, so other people's taste is a wide thing.

It is user-based collaborative filtering: your choices are compared with other users' ratings by cosine similarity, and the dishes similar people rated highest come first. The notebook also draws charts of the ratings.

> [Version 2](https://github.com/enwsbayar/meal-recommender-v2) has the same method with a better design. Start there if you want to read the code.

## Run it

The project is inside `Meal Recommender.zip`.

```bash
git clone https://github.com/enwsbayar/meal-recommender-v1.git
cd meal-recommender-v1
# unzip "Meal Recommender.zip", then:
cd "Meal Recommender"
pip install flask pandas scikit-learn openpyxl matplotlib jupyter
jupyter notebook foodRecommender.ipynb
```

Choose *Run → Run All Cells*. The browser opens http://127.0.0.1:5000.

```
foodRecommender.ipynb   the app and the charts
excelConverter.ipynb    turns the raw data into the Excel file
Data/                   raw_data.csv, data.xlsx
YemekOneriSistemi.pdf   the project report, in Turkish
```
