# CS 203 · Semester II, 2026–27

[Course website](https://nipunbatra.github.io/stt-ai-27/)

GitHub Actions renders and publishes the site on every push to `main`. See [deployment runs](https://github.com/nipunbatra/stt-ai-27/actions/workflows/publish.yml).

Edit the homepage in `index.qmd` and the responsive styles in `course.css`.

With Quarto installed, run from this directory:

```sh
quarto preview
```

Run `quarto render` to build the static site in `docs/`. The generated directory is ignored by Git. Serve its contents at the site root or a subpath.

Before the term starts, check the timetable and TA assignments against any departmental revisions. Edit the shared navigation and Slack link in `_header.html` when the invite expires.
