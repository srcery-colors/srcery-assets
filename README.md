# Srcery asset repository

This repository contains static assets used for the various Srcery themes and projects.

## Previews

Click to expand previews

<details>
<summary><strong>Swatch</strong></summary>

![hard_black](./swatch/hard_black_24.jpg)
![black](./swatch/black_24.jpg)
![bright_black](./swatch/bright_black_24.jpg)
![dark_red](./swatch/dark_red_24.jpg)
![dim_red](./swatch/dim_red_24.jpg)
![red](./swatch/red_24.jpg)
![bright_red](./swatch/bright_red_24.jpg)
![dark_green](./swatch/dark_green_24.jpg)
![dim_green](./swatch/dim_green_24.jpg)
![green](./swatch/green_24.jpg)
![bright_green](./swatch/bright_green_24.jpg)
![dark_yellow](./swatch/dark_yellow_24.jpg)
![yellow](./swatch/yellow_24.jpg)
![bright_yellow](./swatch/bright_yellow_24.jpg)
![bright_blue](./swatch/bright_blue_24.jpg)
![blue](./swatch/blue_24.jpg)
![dark_blue](./swatch/dark_blue_24.jpg)
![magenta](./swatch/magenta_24.jpg)
![bright_magenta](./swatch/bright_magenta_24.jpg)
![cyan](./swatch/cyan_24.jpg)
![bright_cyan](./swatch/bright_cyan_24.jpg)
![teal](./swatch/teal_24.jpg)
![white](./swatch/white_24.jpg)
![bright_white](./swatch/bright_white_24.jpg)
![bright_orange](./swatch/bright_orange_24.jpg)
![orange](./swatch/orange_24.jpg)
![gray1](./swatch/gray1_24.jpg)
![gray2](./swatch/gray2_24.jpg)
![gray3](./swatch/gray3_24.jpg)
![gray4](./swatch/gray4_24.jpg)
![gray5](./swatch/gray5_24.jpg)
![gray6](./swatch/gray6_24.jpg)

</details>

<details>
<summary><strong>Logo</strong></summary>

![glyph](logo/glyph.svg)

![logo\_circle.svg](logo/logo_circle.svg)

![logo.svg](logo/logo.svg)

![logo\_url.svg](logo/logo_url.svg)

</details>

<details>
<summary><strong>Web</strong></summary>
![favicon](web/favicon.svg)
</details>

<details>
<summary><strong>Banners</strong></summary>

![title.png](title.png)
![terminal\_title.png](terminal_title.png)

</details>

<details>
<summary><strong>Vim</strong></summary>

![c rs](vim/1_c_rs.png)
![py_ts](vim/2_py_ts.png)
![popup](vim/3_popup.png)
![diagnostic](vim/4_diag.png)
![diff view](vim/5_diff.png)
![md term](vim/6_md_term.png)

![vim/lightline.png](vim/lightline.png)
![vim/airline.png](vim/airline.png)

</details>

<details>
<summary><strong>Emacs</strong></summary>

![emacs/lisp.png](emacs/lisp.png)
![emacs/py-js.png](emacs/py-js.png)
![emacs/rs-magit.png](emacs/rs-magit.png)
![emacs/org-c.png](emacs/org-c.png)

</details>

<details>
<summary><strong>Vivid</strong></summary>

![vivid/preview.png](vivid/preview.png)

</details>


## Development
### Swatch script

Script to generate swatch images (small square fully colored images referenced
in tables)

```js
// Default size is 24x24
pnpm run swatch

// Custom size
pnpm run swatch -- 50
```

### SVG Formatting

Use [scour](https://github.com/scour-project/scour) for svg formatting. This is the equivalent of saving as "Optimized SVG" in inkscape with default settings.

```bash
scour logo/glyph.svg optimized.svg
```


> [!IMPORTANT]
> Don't modify `src/logo_border.svg`. It's the old version of the logo (palette v1), there are still projects referencing this asset in this
location.

## License

 <p xmlns:cc="http://creativecommons.org/ns#" xmlns:dct="http://purl.org/dc/terms/"><a property="dct:title" rel="cc:attributionURL" href="https://github.com/srcery-colors/srcery-assets">Srcery Assets</a> by <a rel="cc:attributionURL dct:creator" property="cc:attributionName" href="https://github.com/srcery-colors">Daniel Berg and srcery-colors contributors</a> is licensed under <a href="https://creativecommons.org/licenses/by/4.0/?ref=chooser-v1" target="_blank" rel="license noopener noreferrer" style="display:inline-block;">CC BY 4.0<img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/cc.svg?ref=chooser-v1" alt=""><img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/by.svg?ref=chooser-v1" alt=""></a></p> 

