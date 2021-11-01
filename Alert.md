Options:
* `dismissible` (boolean, optional)
* `show` (boolean, optional)
* `variant` (string, required)

The `variant` option should corresponding to a Bootstrap theme color, i.e `primary`, `secondary`, `danger`, etc.

```blade
<x-bs::alert variant="danger">This is a danger-style alert.</x-bs::alert>
```

You can make an alert [dismissible][1] by adding the `dismissible` option. This will automatically add a close button:
```blade
<x-bs::alert dismissible variant="success">That action was successful.</x-bs::alert>
```

[1]: https://getbootstrap.com/docs/5.0/components/alerts/#dismissing