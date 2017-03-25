```json
{
    "site": {
        "name": "Site title",
        "lang": "en",
        "theme": "basic",
        "author": "author name",
        "description": "Site description",
        "keywords": "flaty, cms"
    },
    "menu": {
        "/": "Home Page"
    },
    "plugins": [

    ]
}
```
On the main config, which is a json file, there is a 3 main parts

the site part which is generally used for main site variable like the site title and the theme currently used.
the menu part, can be set to anything.
plugins, which requires to be autoloaded at the start of flaty. more of this on plugins part.

all these config settings are accessible inside the content pages.