### Business logic vs Application logic
* Business logic: the logic created to satisfy the requirements of the user / customer
    * Ex: customer can only withdraw X amount of money at a time 
* Application logic: all other logic
    * Ex: clicking a button opens a page to make a withdraw


## Data encoding formats
### Character Encodings

| **Feature**              | **UTF-8**                                        | **ASCII**                                |
|--------------------------|--------------------------------------------------|------------------------------------------|
| **Character Set**        | Variable length: 1-4 bytes per character (Unicode) | 128 characters: Standard English letters, digits, symbols, and control characters |
| **Encoding Ratio**       | Variable (depends on character); ASCII chars = 1 byte, other Unicode chars = 2-4 bytes | 1 byte per character (7-bit)             |
| **Space Efficiency**     | Efficient for English text, less efficient for scripts with many non-ASCII characters | Efficient for English and limited character sets |
| **Readability**          | High readability (supports all Unicode characters) | High readability for English; limited by 128-character set |
| **Use Cases**            | Web content, text files, modern software; universal standard for text encoding | Legacy text files, older protocols, some control characters in data transfer |
| **Decoding Complexity**  | Decoded natively by most systems and applications | Simple decoding; supported universally  |
| **Padding**              | No padding required                              | No padding required                      |
| **Supports Binary Data** | No, designed for text (Unicode)                  | No, designed for text (7-bit ASCII only) |
| **Example**              | `Hello world` in UTF-8 remains "Hello world"; emojis like 😊 are encoded with multiple bytes | `Hello world` in ASCII is "Hello world"  |


### Binary-to-Text Encodings

| **Feature**              | **Base64**                                   | **Hexadecimal (Base16)**                  |
|--------------------------|---------------------------------------------|-------------------------------------------|
| **Character Set**        | 64 characters: A-Z, a-z, 0-9, +, /          | 16 characters: 0-9, A-F                   |
| **Encoding Ratio**       | 4:3 ratio (increases size by ~33%)           | 2:1 ratio (doubles the size)              |
| **Space Efficiency**     | Less space-efficient than binary but more efficient than Hex (33% overhead) | Less space-efficient (100% overhead)       |
| **Readability**          | Low readability (mix of letters, digits, symbols) | Medium readability (only digits and letters) |
| **Use Cases**            | Transmitting binary data over text-based protocols (HTTP, email), embedding data in web pages (data URLs), APIs | Debugging, representing binary data, cryptographic hashes |
| **Decoding Complexity**  | Requires Base64 decoding; moderate complexity | Simple decoding; can be done manually     |
| **Padding**              | Uses `=` padding to ensure length is a multiple of 4 | No padding required                       |
| **Supports Binary Data** | Yes, converts binary data to ASCII           | Yes, converts binary data to ASCII        |
| **Example**              | `SGVsbG8gd29ybGQ=` for "Hello world"        | `48656C6C6F20776F726C64` for "Hello world" |

### Security Encodings
| **Feature**              | **URL Encoding**                                      | **HTML Encoding**                                 |
|--------------------------|--------------------------------------------------------|---------------------------------------------------|
| **Character Set**        | Percent encoding: 0-9, A-F for encoded characters; reserved characters remain | HTML entities: `&lt;`, `&gt;`, `&amp;`, etc.     |
| **Encoding Ratio**       | Increases size depending on the number of special characters (3x for each encoded character) | Varies, generally adds a few extra characters per encoded entity  |
| **Space Efficiency**     | Increases size based on special characters encoded (e.g., `space` → `%20`)               | Slight increase in size due to encoded characters (e.g., `<` → `&lt;`) |
| **Readability**          | Low readability for URLs with many encoded characters like `%20` for spaces          | Medium readability; encoded characters are human-readable but can clutter text  |
| **Use Cases**            | Encoding special characters in URLs, query strings, and form data for safe transmission | Preventing XSS attacks, ensuring correct display of special characters in web content |
| **Decoding Complexity**  | Simple decoding; can be done manually or by browsers   | Simple decoding; automatically handled by web browsers |
| **Padding**              | No padding, but multiple characters for each special character encoded                 | No padding required; each encoded character uses an entity format (`&`...`;`)  |
| **Supports Binary Data** | Indirectly, for encoding binary data in a URL-friendly format                          | No, designed for encoding text to display correctly in HTML or to prevent XSS |
| **Example**              | "Hello world" becomes `Hello%20world` in URL encoding                                 | `<div>Hello & welcome!</div>` becomes `&lt;div&gt;Hello &amp; welcome!&lt;/div&gt;`   |

