the `content` folder holds all what you may call site data. it replaces a database.

the internal router of flaty, upon getting a request, try to load the associated file and render it out.

if the request is empty it loads a default `index.md` which is generally the landing home page.

**for example:**

if you access this URL `http://yoursite.com/page-name`, the router tries to first fine a file in this location `content/page-name.md` if it doesn't find it, it looks at this location `content/page-name/index.md`, as an order of priority, if none of these was found it throws a 404 status and renders a not found page. otherwise it loads and renders the file.

## File Content:

every file inside content folder, should contain 2 parts:

first, the header part, which holds description variables, like the page title, or the layout used to render the current file, or which plugin is supposed to handle it, and any other optional data the user needs.

second, the content of the file, which is currently written in `html`, and can parse the same `pseudo code` that is used for `themes` to show config variables, or the same header data.

both of these parts should be separated by a special separator used by Flaty `---` that should be added in a newline on its own.

### Note:
The content is optional, but the separator is required.






 