# Usage examples
In general, you'll want to type something in this pattern:  
`pyborgeous <CHARSET> <TEXT STRING> <OUTPUT FILE>`  
or  
`pyborgeous <CHARSET> <ADDRESS FILE> <OUTPUT FILE>`

For example:  
`pyborgeous -cm unicode -t 'Hello, world!' -o address.txt`  
This will produce an address of a page with the text 'Hello, world!', where the rest of the page is filled with spaces, and then output is to address.txt in your current working directory.  
Address.txt can be used to reverse the operation and find the related page just like this:  
`pyborgeous -cm unicode -af address.txt -o page_text.txt`  
This will produce the text on the page located at said address in the library.  
  
Options are grouped and are mutually exclusive as follows:  
### 1. Charset group  
You need to pick exactly one  
`-c  charset` is used to specify custom charset, like this: `-c 0123456789ABCDEF`  
`-cf charset_file` is used to specify custom charset from a file, like this: `-cf charset.txt`  
`-cm charset_mode` is used to specify predefined charset, like this: `-cm unicode`  

`binary` - `01`  
`morse` - ` .-`  
`borges` - original charset, which is Latin alphabet without letters l, s, w, and x, with dot, space and comma.  
`classic` - charset used at [libraryofbabel.info](https://libraryofbabel.info/), but I haven't done any checks for consistency.  
`full` - charset with all Latin alphanumerics, `A-Za-z0-9`, and all the ASCII punctuation.  
`unicode` - all the characters in the Unicode, if they are printable.  
`unicode_short` - same, but the page address (and only address) is encoded with a shorter set, which does not include punctuation.  
  
**I should explicitly state that for decoding a string from address you need to use the same charset with which it was encoded.**  
  
### 2. Search group
You need to pick exactly one of these too  
`-t text` is used to search for an address of a page that contains said text, like this `-t 'mcv mvc mcv mcv mcv mcv mcv'`  
`-tr text_random` is used to search for an address of a page that contains said text (the text will be wrapped with random characters, the same as -t but the result will be different, just try it yourself)  
`-tf text_file` is used to search for an address of a page that contains said text from a text file, **input longer that 3200 characters will be truncated**  
`-pa page_address` is used to search for a text on the said page  
`-af address_file` is used to search for a text on the page from said file, like this `-af address.txt`  
  
### 3. Output group  
This one is optional  
`-o file` is used to write the program output to file, like this `-o output.txt`
Be careful, it will overwrite files if they already exist without prompt