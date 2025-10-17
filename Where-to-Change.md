## Easiest way

The easiest way to find which file to change is by searching.

1. Navigate the [CWTS](http://www.cwts.edu/) website and identify the place you want to change
2. Select a few words surround the area you want to change and search it in [GitHub code search](https://docs.github.com/en/search-github/github-code-search/using-github-code-search). Be sure to search within `cwts-edu/cwts-web` repository
3. In the search result page, find the file you need to change

## Understand the file structures

<dl>
<dt>src/pages</dt>
<dd>Static routing and dynamic routing, e.g. homepage</dd>
<dt>src/layouts</dt>
<dd>Page template components</dd>
<dt>src/components</dt>
<dd>Reusable components used in pages and layouts</dd>
<dt>src/content</dt>
<dd>Content collections, e.g. sub-section pages, faculty bio, and configuration data files (YAML, CSV)</dd>
<dt>src/scripts</dt>
<dd>Client-side scripts</dd>
<dt>src/libs</dt>
<dd>Server-side scripts</dd>
<dt>src/icons</dt>
<dd>Icon svg files used by Icon component. They are included in html inline.</dd>
<dt>src/assets</dt>
<dd>Images and CSS imported by Astro. They will be optimized by Astro.</dd>
<dt>public</dt>
<dd>Static files</dd>
</dl>

## Section Pages

Section pages are defined in 2 parts:

- `src/content/pages`: Markdown files that defines the content and path
- `src/pages/[...slug].astro`: Read the content of content pages, apply the layout template
- `src/pages/other/path.astro`: Apply page specific layout template to specific page

To create a new page, create a new Markdown or MDX file in `src/content/pages`. It will generate a new page in corresponding place. If special style is needed:

- Add HTML code into Markdown. Tailwind classes are available for styling;
- Use MDX which can import custom component;
- Create a new page in `src/pages` in corresponding path to apply a different layout template.

## Menu

Menu items are defined in `src/content/menu/en.yml` (for English) and `src/content/menu/zh.yml` (for Chinese). An item can be specified in 2 ways.

First referring to a page:

```yaml
page: path/to/the/page
noUrl: true # Optionally create a non-clickable menu item
```

The value of `page` field is the path under `src/content/pages` without file extension name. The page title is used as the menu item name, and the page URL is the target of the menu link.

Build will fail if a menu item refers to an non-existing page. So it is perfered way to link to internal pages.

The second way is setting the menu item name and URL directly:

```yaml
name: Menu Item Name
url: /path/to/the/url
```

The `url` can be anything, even to external sites. If `url` is missing, the menu item is not clickable.

Both menu items can have children menu. The UI component, namely `src/components/header/MobileNavbar.astro` and `src/components/header/Navbar.astro`, will choose the right style to render the children. Currently we render up to 3 levels of menu items.

