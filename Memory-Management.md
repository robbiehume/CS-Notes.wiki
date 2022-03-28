* **Memory leak:** memory that hasn't been freed and there is no was to access (or free) it 
* **Dangling pointer:** points to memory that has already been freed
    * Trying to access it may cause a **segmentation fault**