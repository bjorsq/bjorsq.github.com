# bjorsq.net

My personal website, built with [Jekyll](https://jekyllrb.com/) and published by GitHub Pages from the `main` branch.

## Running it locally

Needs Ruby 3.2 or newer (`.ruby-version` has the version used here).

    bundle install
    bundle exec jekyll serve

Then open http://localhost:4000/

## Adding content

- **Recipes:** add a Markdown file to `_posts/` with `category: recipes`
- **Podcast episodes:** add an entry to the top of `_data/podcast.yml`; the MP3 is served from `https://media.bjorsq.net/podcast/`, and `size` is its size in bytes
- **Videos:** add an entry to `_data/videos.yml`, and put the MP4 and a JPG thumbnail with the same name in `https://media.bjorsq.net/videos/`
