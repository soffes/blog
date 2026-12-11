# Blog

This is the content for [my blog](https://blog.soff.es/). The source code for the site is [also on GitHub](https://github.com/soffes/blog.soff.es).

Please do not use or distribute my posts without permission.


## Nerd Things

Posts are structured with the following format:

    published/YYYY-MM-DD-PERMALINK/PERMALINK.md

The markdown file may contain [front matter](https://jekyllrb.com/docs/frontmatter/). The first `<h1>`'s text will be treated as the title of the post unless it is specified in front matter. If both are missing, the permalink is used.

Images are included in the post's folder. All image URLs are specified relative to the markdown file.

A cover image may be present. It is specified as `cover_image` in the front matter.

Tags may also be present. The are specified as a [YAML list](https://en.wikipedia.org/wiki/YAML#Lists) in the front matter.


### Creating a New Post

Run the following command:

    $ rake new 'My Great Post'

This will ensure the slug for the post isn’t already taken, create the directory with the proper date, create a markdown file in the directory, and open the markdown file in the desired editor. Time saver.


### Editing the Most Recent Post

It’s fairly common that I have a typo in a post. To quickly edit the most recent post, run the following command:

    $ rake recent

Easy as that.


### Adding Photos to a Post

Lay the post out in the photo row editor (`rake tools` in the site repo),
pointing it at a folder of full-size exports. Paste the markup it gives you into
the post, then pull across only the photos the post actually ended up using:

    $ rake "import[2025-12-31-2025, ~/Desktop/exports]"

Images are resized so the longest edge is 2048px, preserving HDR gain maps. It
reads the post to decide what to copy, including the front matter cover image,
so photos you cut while editing are left behind. Re-running it only copies
what's missing.


### Publishing Images

The site's `srcset` points at pre-generated sizes on the CDN. To build them and
upload:

    $ S3_BUCKET=<bucket> rake publish

That generates any missing `NAME-1024.jpg`, `-512` and `-256` into
`tmp/thumbnails` and syncs them to S3. Set `DRY_RUN=1` to see what would be
uploaded, or `POST=<slug>` on `rake thumbnails` to work on one post.
