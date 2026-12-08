## Project images

Put image files in the `images` folder at the same level as `index.html`.

```text
images/
	perfil.jpg
	proyectos/
		proyecto-01/
			portada.jpg
			imagen-01.jpg
			imagen-02.jpg
			imagen-03.jpg
			imagen-04.jpg
			imagen-05.jpg
			imagen-06.jpg
		proyecto-02/
			portada.jpg
			imagen-01.jpg
			imagen-02.jpg
			imagen-03.jpg
			imagen-04.jpg
			imagen-05.jpg
			imagen-06.jpg
		proyecto-03/
			portada.jpg
			imagen-01.jpg
			imagen-02.jpg
			imagen-03.jpg
			imagen-04.jpg
			imagen-05.jpg
			imagen-06.jpg
```

`perfil.jpg` is used for the homepage hero and About portrait. `portada.jpg` is used on the homepage and Work page, and as the large case-study image. `imagen-01.jpg` through `imagen-06.jpg` fill the case-study gallery from left to right, then top to bottom.

Use the exact filenames above, or update each project's `images` list in the `PROJECTS` section near the top of `app.js`. JPG, PNG, and WebP files work; if you use another format, change the filename extension in `app.js` too. Missing files leave the labeled visual placeholders in place.

## Main code sections

- `app.js`: bilingual text, project details and image filenames, contact links, then site behavior.
- `style.css`: base styles, navigation, homepage and cards, project pages, About, process and contact, responsive rules, then the final editorial palette overrides.
