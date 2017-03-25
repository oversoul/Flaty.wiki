Themes are located in a sub directory under `themes` folder, its supposed to have at least one file, named `index.tpl` which is the default layout file used in rendering the content of the site. 

the `.tpl` is the required default extension for themes files, written in html and a pseudo code, resembling a bit the twig way of doing things, it's relatively easy and not as complete as twig.

**For example:**

* to echo out a variables content, in case it's not defined, nothing is displayed.
```twig
<!-- display the site name defined in the main config -->
{{ config.site.name }}
```

* a foreach loop can be done this way.

```twig
<!-- config.menu holds the config menu, and index is the loop index, created by default inside the loops. -->
{% for name in config.menu %}
	<li><a href="{{ index }}">{{ name }}</a></li>
{% endfor %}
```

* Including another file inside the theme file can also be done using this syntax, this can be used in case of using header and footer files.

```twig
<!-- note the the folder is also needed -->
{% include 'basic/header' %}
```


...more of this syntax later.


## Page header

page's header variable can be displayed in the theme's files too, but they are under the global `page` name, so to display the current page title, use something like this.


```twig
{{ page.title }}
```


## Page content

Current page content is stored in the `content` variable `{{ content }}`


### Note:

the spacing between curly braces and variable name is required.