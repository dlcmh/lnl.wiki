## (I) Create a new Next.js doc site

### (A) Go to your vercel.com dashboard

https://vercel.com/dashboard - click _New Project_

In the Clone Template section, click _Browse All Templates →_

Click _Documentation Starter Kit_ - this builds a [Nextra](https://github.com/shuding/nextra)-powered (branch: `master`) site that uses its [`nextra-theme-docs`](https://github.com/shuding/nextra/tree/core/packages/nextra-theme-docs) package (branch: `core`)

Follow the instructions to connect the deployment on Vercel to your git repository.

In the Create a Team section, click _Skip_ - enjoy viewing the deployment animation and reading the logs.

### (B) Edit for a nicer vercel.com subdomain and project name

Click _Go to Dashboard_ > _Edit_ (next to repo name) > _Domains_ > _Edit_ (next to auto-generated domain) and replace with your desired subdomain - you'll be prevented from entering duplicates.

Click _General_ (in the sidebar) replace with your desired vercel.com project name.

## (II) Local development

### (A) Clone the newly-created repo to local for development

`yarn install`

`yarn dev`

### (B) Explore

#### In `theme.config.js`, change:

- `repository: 'https://github.com/shuding/nextra'` to `${your_doc_repo}`
- `titleSuffix: ' – Nextra'` to eg `titleSuffix: ' | LnL',`
- `footerText: <>MIT {new Date().getFullYear()} © Nextra.</>` to `footerText: <>MIT {new Date().getFullYear()} © LnL.</>`

#### Amend the structure of the sidebar menu in `meta.json` files.

#### MDX goodness.

## (III) Enabling [Stork Search](https://stork-search.net) ([repo](https://github.com/jameslittle230/stork))

Hacky steps ahead, as for some reason, the author(s) have not decided to make it active out of the box.

Bump the versions, with the following command, of the `next`, `nextra`, & `nextra-theme-docs` libraries to match those in `swr-site`:

`yarn add next@^11.0.1 nextra@^1.0.0-beta.2 nextra-theme-docs@^1.2.0-beta.2`

`git clone https://github.com/vercel/swr-site`

Copy the `bin` folder from `swr-site` to `${your_doc_repo}` - in this folder is the compiled executable (that only can run in *nix environments).

In `package.json`, change `"build": "next build"` to `"build": "STORK_PATH=$(pwd)/bin/stork.bin next build"`

Search for `unstable_stork` settings in `swr-site` and ensure `${your_doc_repo}` has this set up the same way.

### Source code for Stork Search invocations

`git clone https://github.com/shuding/nextra`

Checkout the `core` branch.

Observe that `packages/nextra/src/index.js` calls (A) `packages/nextra/src/loader.js` & (B) `packages/nextra/src/stork-index.js`.

Files (A) & (B) are still calling deprecated Stork Search APIs. They are responsible for building the search index from the content inside a filtered list of files (MD & MDX only). These calls aren't compatible with the latest macOS executables, hence this search can't be run locally on macOS machines.

## (IV) Benefits...

### (A) Hosting Next.js sites on vercel.com

- kinda DDOS-proof - `wrk -t10 -c100 -d10s --latency ${your_doc_site}` gets your IP banned after a few runs, router restart required if on ISP-provided dynamic IP
- `next build` can take up quite a lot of memory - this isn't a constraint on vercel.com
- spin up tons of doc sites

### (B) Stork Search vs Algolia DocSearch

- site can be private or behind a firewall

### (C) Nextra vs Docusaurus

- MDX
- access to Next.js features such as `getStaticProps`, `getServerSideProps`, etc
- easy to clone `swr-site` & modify to requirements