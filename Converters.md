<i id="wiki-icon">🔄</i>
<p id="wiki-perex">Conversion of images to <a href="https://en.wikipedia.org/wiki/WebP">WebP</a> and <a href="https://en.wikipedia.org/wiki/AVIF">AVIF</a>.</p>

Thumbnails are converted automatically when `formats` is set in the [configuration](Configuration#options). The converters can be used on their own too.

## [Format](https://github.com/hermajan/imagony/blob/master/src/Converters/Format.php)
Enum of supported formats: `Format::WEBP` (`webp`) and `Format::AVIF` (`avif`).

### fromConfig
`Format::fromConfig(string|int|self $value): self` creates a format from `webp`, `Webp`, a class constant like `Image::WEBP` or `IMAGETYPE_WEBP` / `IMAGETYPE_AVIF`. Throws `\InvalidArgumentException` for an unsupported format.

## [Converter](https://github.com/hermajan/imagony/blob/master/src/Converters/Converter.php)
Abstract class for converters. The converted file is saved next to the original with the extension appended (`image.jpg` → `image.jpg.webp`).

### convert
`convert(string $path, bool $replace = false): bool` converts one file. Returns `true` when the file was converted, `false` when it does not exist, is already in the format, the converted file exists already (and `$replace` is `false`) or the image can not be read.

Throws [`UnsupportedFormatException` or `NoDriverException`](Diagnostics#exceptions) if PHP can not write the format at all.

### convertFolder
`convertFolder(string $path, bool $replace = false, array $masks = ["*"]): void` converts all files in the folder (including subfolders) whose names match the [masks](https://symfony.com/doc/current/components/finder.html#file-name).

### save
`save(string $filename)` writes the converted file with the driver which supports the format ([ImagineFactory](Diagnostics#imaginefactory)).

## [WebpConverter](https://github.com/hermajan/imagony/blob/master/src/Converters/WebpConverter.php) and [AvifConverter](https://github.com/hermajan/imagony/blob/master/src/Converters/AvifConverter.php)
Classes that extend [Converter](#converter) for WebP and AVIF.

```php
use Imagony\Converters\{AvifConverter, WebpConverter};

(new WebpConverter())->convert("/var/www/public/images/photo.jpg");
(new AvifConverter())->convertFolder("/var/www/public/images", false, ["*.jpg", "*.png"]);
```
