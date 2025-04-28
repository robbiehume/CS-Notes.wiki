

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
    soup = BeautifulSoup(html_doc, 'html.parser')  # Parse using BeautifulSoup
    print(soup.body.div.p.text)  # print the p element content
    ```
* **NOTE**: to handle the response decoding process effectively, it is always better to use `.content` instead of `.text` while using Beautiful Soup
  * ```py
    response = requests.get("https://quotes.toscrape.com/")
    soup = BeautifulSoup(response.content, 'html.parser')
    ```

## Retrieve elements
* **Initialize tree parser**: `soup = BeautifulSoup(html_doc, 'html.parser')`
* **Get element(s)**: `soup.body.div ...`
* **View formatted element(s)**: `soup.prettify()`; `soup.body.div.prettify()`
* **Get element attribute**: `soup.body.div.a.get('href')`

