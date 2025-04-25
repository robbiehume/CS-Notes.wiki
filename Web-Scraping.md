

## Overview


## Beautiful Soup
### General
* **Beautiful Soup** is a widely used Python library for web scraping and parsing HTML and XML documents
* It offers a straightforward and flexible method to navigate and extract data from web pages, making it an indispensable tool for individuals who are required to gather and analyze data from the internet
* Beautiful Soup can handle various parsing tasks, such as searching for and manipulating tags, attributes, and text within HTML documents

### Initiate tree
*   ```py
    from bs4 import BeautifulSoup
    
    with open('page.html', 'r') as f:
        html_doc = f.read()
    tree = BeautifulSoup(html_doc, 'html.parser')  # Parse using BeautifulSoup
    print(tree.body.div.p.text)  # print the p element content
    ```

## Retrieve elements
* **Initialize tree parser**: `tree = BeautifulSoup(html_doc, 'html.parser')`
* **View formatted tree**: `tree.prettify()`
* **Get element**: `tree.body.div ...`
* **Get element attribute**: `tree.body.div.a.get('href')`

