# Pantry Pick

**Start with an ingredient you already have.** Pantry Pick is a small JavaScript app that searches TheMealDB and opens a recipe you can cook from.

## Try it

From the project folder, start a local server with Python 3.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://127.0.0.1:8000), enter an ingredient such as `salmon`, and click the search button. Select the recipe photo to see the cuisine, an ingredient preview, and cooking instructions. Recipe data and photos require an internet connection.

## How it works

JavaScript calls TheMealDB's ingredient filter and renders a matching meal card with a name and photo. Selecting the card fetches the recipe details by name. If the ingredient search returns no matches, the page shows an empty-result message. [TheMealDB API](https://www.themealdb.com/api.php)

| File | Role |
| --- | --- |
| [`index.html`](index.html) | Search and recipe layout |
| [`meal.js`](meal.js) | API requests and rendering |
| [`style.css`](style.css) | Page and recipe card styling |

## Credits

Originally built at **WECEhacks** by Sarah Schaber, Sreenidhi Vijayaraghavan, and Aishee Mondal. Recipe data and photos are provided by TheMealDB.
