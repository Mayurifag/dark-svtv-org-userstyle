# Contributing

For a style issue, include the page URL and a screenshot of the problem.

Edit `dark-svtv-org.user.css` directly. Use two spaces for indentation and
group selectors that share the same styles. Preview the change in Stylus on
the affected page. Leave version bumps to the maintainer.

Run the CSS and Markdown checks with Node.js 26 before opening a pull request:

~~~sh
npm ci
npm test
~~~
