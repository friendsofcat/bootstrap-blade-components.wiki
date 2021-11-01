Options:
* `animated` (boolean, optional)
* `label` (boolean, optional)
* `max` (integer, optional)
* `min` (integer, optional)
* `striped` (boolean, optional)
* `value` (integer, required)

Examples:

```blade
<x-bs::progress :value="50" />
```
```blade
<x-bs::progress animated striped :value="75" />
```
```blade
<x-bs::progress animated label striped :value="75" />
```
```blade
<x-bs::progress :max="5" :min="3" :value="4" />
```