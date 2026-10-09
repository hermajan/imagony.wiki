<i id="wiki-icon">📣</i>
<p id="wiki-perex">Images in the 1.91:1 ratio for <a href="https://ogp.me/">Open Graph</a>.</p>

## [Image](https://github.com/hermajan/imagony/blob/master/src/OpenGraph/Image.php)
Class `Imagony\OpenGraph\Image` for converting images to the 1.91:1 ratio used by social networks.

### convert
`convert(string $source, string $destination, string $fallback): string`

- Returns `$destination` when it exists already.
- Landscape images are cropped (`EXACT`) to the 1.91:1 ratio.
- Other images are placed in the centre of a white 1.91:1 canvas.
- If `$source` does not exist, `$fallback` is converted instead. When the image can not be read or saved, the path `$fallback` is returned.

```php
use Imagony\OpenGraph\Image;

$path = (new Image())->convert(
    "/var/www/public/images/article.jpg",
    "/var/www/public/og/article.jpg",
    "/var/www/public/images/no-image.png"
);
```
