## Files and code
Gdrive is your file system, where documents are converted to markdown files. The code being applied to them is in github. Combined, you get rendered HTML.

However, directories can exist in both. For example, there is a /icons folder in Gdrive and in Github, both accessible from your domain. We try to keep icons that you don't change much in the codebase directory.

## Sidekick
publish, unpublish, and see plugins for the Block Library, Tagger (both seen when editing documents) and the Accessibility tool (seen only on .page URLs).
If you were using Sidekick 6 and downloaded 7, you may need to go to a .page url and "Add this project" from right-clicking on the icon to get all the features.

## Templates + page theme
At the most basic level, when a "template" or "theme" value is added to a page metadata table, it will add that value as a class on the BODY tag. Styles or scripting can be applied based on these body classes. Themes are defined in the styles.css with variables, which point to the required color/config based on the value. 

## Page metadata + indexes
Different templates can have different metadata, we've created Library items for each, with the usual page metadata. At a basic level, any key-value pairs entered in the page metadata will simply show in the HEAD. When we need to collect values in order to do something with it, it needs to be indexed. For example, we collect "author" from the blog-article page metadata to use for filtering articles later. We don't use the "date" field for anything, it just sits in the HEAD for search engine use mainly.

Page template values will their load specific styles and scripts. First, the name is added to the valid list in scripts.js, and then a new directory in the code under /templates/ is created and must have a CSS and a JS file (similar to how blocks are created).

We also have 3 "template" values that can be applied to hide parts of the header nav (typically used on lp1/lp2 pages):
`no-header` (hides header, nav, and breadcrumb)
`no-nav` (hides only the nav)
`no-breadcrumb` (hides only the breadcrumb).
Example: https://www.learninga-z.com/site/lp1/free-trials-2024

To bulk-apply certain metadata to all pages under a directory, use the "metadata" sheet. You'll see that all pages under /breakroom-blog have "blog-article" for template defined.

## Redirect sheet
Individual links "before" and "after" only can be added to the "redirects" sheet. Query parameters are ignored, and regex can't be used. Those redirects need to be handled at the CDN.



