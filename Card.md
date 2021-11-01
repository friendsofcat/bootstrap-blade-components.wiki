Start a card with the `<x-bs::card>` component:

```blade
<x-bs::card>
    <!-- Card contents -->
</x-bs::card>
```

You can then use various other components to populate the card’s contents.

## Headers
Define a card header with the `<x-bs::card-header>` component:

```blade
<x-bs::card>
    <x-bs::card-header>Card Header</x-bs::card-header>
</x-bs::card>
```

## Body
Define a card body with the `<x-bs::card-body>` component:

```blade
<x-bs::card>
    <x-bs::card-header>Card Header</x-bs::card-header>
    <x-bs::card-body>
        <p class="card-text">This is the card body.</p>
    </x-bs::card-body>
</x-bs::card>
```

## Footers
Define a card footer with the `<x-bs::card-footer>` component:

```blade
<x-bs::card>
    <x-bs::card-header>Card Header</x-bs::card-header>
    <x-bs::card-body>
        <p class="card-text">This is the card body.</p>
    </x-bs::card-body>
    <x-bs::card-footer>Card Footer</x-bs::card-footer>
</x-bs::card>
```

## Images

### Image caps
It is also possible to add [image caps][1] with the `<x-bs::card-image>` component. The component has two **required** required options: `alt` and `src`.

It also has an **optional** `placement` option, which can be either `top` or `bottom`. 

```blade
<x-bs::card>
    <x-bs::card-image alt="Top image cap" placement="top" src="https://example.com/test.jpg"></x-bs::card-image>
    <x-bs::card-body>
        <p class="card-text">A card with a top image cap.</p>
    </x-bs::card-body>
</x-bs::card>
```

```blade
<x-bs::card>
    <x-bs::card-body>
        <p class="card-text">A card with a bottom image cap.</p>
    </x-bs::card-body>
    <x-bs::card-image alt="Bottom image cap" placement="bottom" src="https://example.com/test.jpg"></x-bs::card-image>
</x-bs::card>
```

### Image overlays
If you omit the optional `placement` option, then you can use the `<x-bs::card-image>` component in conjunction with the `<x-bs::card-image-overlay>` component to achieve [image overlays][2]:

```blade
<x-bs::card>
    <x-bs::card-image alt="Image overlay" src="https://example.com/test.jpg"></x-bs::card-image>
    <x-bs::card-image-overlay>
        <p class="card-text">Image overlay content.</p>
    </x-bs::card-image-overlay>
</x-bs::card>
```

[1]: https://getbootstrap.com/docs/5.1/components/card/#image-caps
[2]: https://getbootstrap.com/docs/5.1/components/card/#image-overlays