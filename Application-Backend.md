The backend of Wikipedia Web Mapper is powered by [Flask](http://flask.pocoo.org/) and [Jinja](http://jinja.pocoo.org/), and is handled mainly by the script ```main.py``` and t.

## Table of Contents

- [Receiving the Command](#receiving-the-command)
- [Scraping Data off Wikipedia](#scraping-data-off-wikipedia)
- [Processing all those Data](#processing-all-those-data)

## The Main Page
Nothing too complicated here; the function ```render_template()``` simply gets called to display the ```search.html``` template. The 3 search options are also passed into the function to be displayed on the template as a list of strings:
```Python
@app.route("/")
def index():
    return render_template("search.html", 
    options = ["Search for links from the 1st paragraph", "Search for links from the introduction", "Search for links from the entire page"]) # displays initial search bar
```
The HTML template for the home page is pretty simple too; there are 2 input bars for the URL source and the search depth, 1 drop-down list for the search options and a submit button. Jinja is used to display the search options passed to the ```render_template()``` as options in the drop-down list:
```HTML
<form class="form-inline" method="POST" action="{{ url_for('result')}}">
    <!--Search Form-->
    <div class="input-bar">
        <input type="text" name="search_body" placeholder="Enter URL here..">
    </div> 
    <div class="input-bar">
        <input type="text" name="max_level" placeholder="Enter MAX search depth here..">
    </div>
    <!--Dropdown list-->
    <div class="select-bar">
        <select name="comp_select" class="selectpicker form-control">
            {% for option in options %}
            <option value="{{ option }}">
                {{ option }}
            </option>
            {% endfor %}
        </select>
    </div>
    <!--Button-->
    <button type="submit" class="btn">Create my graph!</button>
</form>
```
Upon receiving a response from 
## The Results Page

