# huangzhimin.com

## Run locally

Install the Ruby version in `.ruby-version`, then run:

```sh
bundle install
bundle exec jekyll serve
```

## Deploy to Cloudflare Pages

Build the site and upload `_site` to the `huangzhimin-com` Pages project in the
destination Cloudflare account. Authenticate Wrangler with that account first.
The Pages production branch is `main`.

```sh
JEKYLL_ENV=production bundle exec jekyll build
CLOUDFLARE_ACCOUNT_ID=7a718accab8ecb289940dc84f4aa8b8e \
  npx wrangler pages deploy _site --project-name huangzhimin-com --branch main
```

Check the deployment at [huangzhimin-com-4aq.pages.dev](https://huangzhimin-com-4aq.pages.dev).
