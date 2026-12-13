# huangzhimin.com

## Run locally

Install the Ruby version in `.ruby-version`, then run:

```sh
bundle install
bundle exec jekyll serve
```

## Deploy to Cloudflare Pages

Deployment is manual: build the site and upload `_site` to the
`huangzhimin-com` Pages project. Log in to Wrangler with the Cloudflare account
that owns the project before uploading.

```sh
JEKYLL_ENV=production bundle exec jekyll build
npx wrangler pages deploy _site --project-name huangzhimin-com --branch master
```

Check the deployment at [huangzhimin-com.pages.dev](https://huangzhimin-com.pages.dev).
