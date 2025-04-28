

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

## Soup HTML tree
* `.tag`
  * Returns HTML object with the tag selected
  * It can be used consecutively to reach a specific tab by following its children
* `.contents` vs `.children`
  * Children of tags can be found in the `.content` list. Instead of retrieving the list, we may use the `.children` generator to iterate through a tag’s children.
* `.descendants`
  * Recursively returns all the children and their children (all the sub-HTML trees) of the tag
* `.strings` vs `.stripped_strings`
  * `.strings returns` all strings in the HTML document, including whitespace characters and strings nested within tags
  * `.stripped_strings` returns only non-empty strings that contain visible text and strips leading and trailing whitespace from each string.
* `.parent` vs `.parents`
  * `.parent` returns the immediate parent of the current tag
  * `.parents` returns an iterator that allows iterating over all the parents of the current tag.
* `.next_sibling` vs `.previous_sibling`
  * `.next_sibling` returns the following sibling tag of the current tag
  * `.previous_sibling` returns the previous sibling tag of the current tag.
* `.next_element` vs `.previous_element`
  * `.next_element` returns the next element in the parse tree after the current element
  * `.previous_element` returns the previous element in the parse tree before the current element.

