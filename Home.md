<i id="wiki-icon">🕹️</i>
<p id="wiki-perex">How to use package.</p>

Symfony bundle and Twig extension for creating thumbnails of images using <a href="https://imagine.readthedocs.io/">Imagine</a>.

## Getting started

Install the package as described in the [README](https://github.com/hermajan/imagony#-installation) and register the bundle in `config/bundles.php`:

```php
return [
    // ...
    Imagony\ImagonyBundle::class => ['all' => true],
];
```

The bundle works without a configuration file. It needs PHP extension GD or Imagick, check the installation with `php bin/console imagony:check` (needs `symfony/console`).

Use it in a Twig template:

```twig
<img src="{{ thumbnail('images/gallery/', item.image, width: 800, height: 600) }}" alt="">
```

## 📚 Documentation

### 🏗️ Foundation
*   **[Configuration](Configuration)**: options of `imagony.thumbnails`, defaults, how configs are merged and the Symfony services of the bundle.

### 🖼️ Images
*   **[Thumbnails](Thumbnails)**: `Thumbnail` class and the Twig function `thumbnail()`, templates, file naming, `clean()` and `generate()`.
*   **[Resizing](Resizing)**: `ResizeFlag` enum and `Resizer`.
*   **[Converters](Converters)**: `Format` enum, `WebpConverter` and `AvifConverter`.
*   **[Placeholder](Placeholder)**: built-in fallback image served by `PlaceholderListener`.
*   **[OpenGraph](OpenGraph)**: `OpenGraph\Image` for 1.91:1 social images.

### 🔍 Diagnostics
*   **[Diagnostics](Diagnostics)**: `Environment`, `DriverInfo`, `ImagineFactory`, `Picture` and the exceptions.
*   **[Commands](Commands)**: console commands `imagony:check` and `imagony:clean`.

### 🧫 Development
*   **[Development](Development)**: how to develop this project and run tests.
