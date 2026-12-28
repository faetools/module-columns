Import the module in the site's configuration, and have the pages render the `head/css` partial of [module-css-bundler](https://github.com/faetools/module-css-bundler) in their head, as the [example site](exampleSite/layouts/_default/baseof.html) does:

```yaml
module:
  imports:
    - path: github.com/faetools/module-columns
```

Then put any number of columns into `columns`:

```go-html-template
{{< columns >}}

{{< column >}}

This is the **first** column.

{{< /column >}}

{{< column >}}

The second one has a list:

- a
- b

{{< /column >}}

{{< /columns >}}
```

A column may hold other shortcodes too.
