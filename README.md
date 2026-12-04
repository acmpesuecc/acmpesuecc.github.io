# ACMPESUECC

The official website for the ACM PES Student Chapter!

## Setup

The site is built with [Anna](https://github.com/anna-ssg/anna), the club's static site generator (tested on `v5.0.0-rc-2`).

### Get Anna

Download the build for your OS from the [Anna releases page](https://github.com/anna-ssg/anna/releases) and extract it.

### Clone

```bash
git clone https://github.com/acmpesuecc/acmpesuecc.github.io.git
```

### Run the development server

Anna offers to create a starter site if the folder you run it from has no `site/` directory, so run it from an empty folder and point it at the repo with `-p`:

```bash
mkdir -p ~/anna-scratch/site && cd ~/anna-scratch
/path/to/anna -p /path/to/acmpesuecc.github.io -s
```

Then visit [http://localhost:8000](http://localhost:8000).

### Build for production

```bash
/path/to/anna -p /path/to/acmpesuecc.github.io
```

The site is written to `rendered/`. Pushes to `new-site` are built and deployed by `.github/workflows/anna.yml`.

### Layout

- `content/` — pages and posts in Markdown
- `layout/` — Go templates and `config.json`
- `static/` — CSS, scripts and images (served under `/static/`)

## Contributing

Want to get involved? Check out the [CONTRIBUTING.md](CONTRIBUTING.md) guide to learn how you can contribute code, suggest improvements, or report issues.

## License

This project is licensed under the MIT License — free for personal and commercial use with attribution.

See the [LICENSE](LICENSE) file for more details.

## Maintainers(s)

[**Achyuth Yogesh Sosale**](https://github.com/achyuthcodes30) - achyuthyogesh0@gmail.com
