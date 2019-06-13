The backend of Wikipedia Web Mapper is powered by [Flask](http://flask.pocoo.org/) and [Jinja](http://jinja.pocoo.org/), and is handled mainly by the script ```main.py```.

## Table of Contents

- [Receiving the Command](#receiving-the-command)
- [Scraping Data off Wikipedia](#scraping-data-off-wikipedia)
- [Processing all those Data](#processing-all-those-data)

## The Main Page
Nothing too complicated here; the function ```render_template()``` in ```index()``` simply gets called to display the ```search.html``` template. The 3 search options are also passed into the function to be displayed on the template as a list of strings:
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
## The Results Page
Once the form above has been submitted, the page ```/result``` gets called, triggering the function ```result()``` in ```main.py```.

The first thing that occurs involves getting all the user input that has been entered in the form of Python variables. Since there are 3 user input fields, there are 3 corresponding variables that we'd expect to create - `source_url`, `max_level` and `search_type`. The last variable `uastring` created doesn't come from a user input - it comes from the type of browser the user was accessing the application from:
```Python
source_url = request.form.get('search_body') # gets search URL from fill-in form
max_level = request.form.get('max_level') # gets max search depth
search_type = request.form.get('comp_select') # gets search mode
uastring = request.headers.get('user_agent') # gets browser type
```

A simple if-elif block is then used to convert the search type to an integer to avoid passing clunky strings across functions:
```Python
# interprets search type picked by user
if search_type == "Search for links from the 1st paragraph":
    search_mode = 1
elif search_type == "Search for links from the introduction":
    search_mode = 2
elif search_type == "Search for links from the entire page":
    search_mode = 3
else:
    search_mode = 0 # or throw some error
```

The ```uastring``` variable is also analysed to determine if the user is indeed accessing the application from a mobile browser:
```Python
# checks browser type of user
isMobileBrowser = False
if "Mobile" in uastring:
    isMobileBrowser = True
```

With all the user input cleaned up, it's time to initiate the web scraping process to retrieve all the nodes and edges needed to create the graph. To do this, the function ```generate_lists()``` from ```process_link.py``` is called:
```Python
# data processing
if source_url: # to edit throw error/exception
    nodeList, linkList = generate_lists(source_url, max_level, isMobileBrowser, search_mode)
```

Last but not least, both the list of nodes and edges ```nodeList``` and ```linkList``` get passed into the HTML template ```result.html```:
```Python
return render_template("result.html", nodeList = nodeList, linkList = linkList)
````