There are two breadcrumb-related components: `<x-bs::breadcrumb>` and `<x-bs::breadcrumb-item>`. A `<x-bs::breadcrumb>` element should contain one or more `<x-bs::breadcrumb-item>` children.

## Breadcrumb items

Options:
* `active` (boolean, optional)
* `href` (string, optional, required if `active` is omitted)

## Complete example
```blade
<x-bs::breadcrumb>
    <x-bs::breadcrumb-item href="/page-one">Parent Page</x-bs::breadcrumb-item>
    <x-bs::breadcrumb-item active>Current Page</x-bs::breadcrumb-item>
<x-bs::breadcrumb>
```