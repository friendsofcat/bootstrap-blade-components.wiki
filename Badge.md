Options:
* `bg` (string, required)
* `pill` (boolean, optional)

The `bg` option should correspond to a Bootstrap theme color, i.e. `primary`, `secondary`, `danger`, etc.

```blade
<x-bs::badge bg="success">Success</x-bs::badge>
```

You can create [pill badges][1] using the `pill` option:

```blade
<x-bs::badge bg="success" pill>Success</x-bs::badge>
```

[1]: https://getbootstrap.com/docs/5.0/components/badge/#pill-badges