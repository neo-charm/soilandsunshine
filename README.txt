SOIL & SUNSHINE: GITHUB PAGES PREVIEW (NOT FOR THE LIVE SERVER)

Every page here carries <meta name="robots" content="noindex, nofollow">,
which tells Google and other search engines not to list it.

There is deliberately NO robots.txt or sitemap.xml in this preview:
- robots.txt only counts at the root of a domain, so on a github.io/project address it is ignored anyway.
- Blocking crawlers with robots.txt would stop Google from seeing the noindex tag,
  and the address could still show up in results. The noindex tag is the reliable method.

.nojekyll stops GitHub from running its Jekyll processor over the files.

HOW TO PUBLISH
1. Create a new repository on GitHub and upload all of these files (including .nojekyll) to it.
2. Settings > Pages > Source: "Deploy from a branch", branch "main", folder "/ (root)". Save.
3. After a minute the preview appears at https://<username>.github.io/<repository-name>/

When the real server is ready, use the LIVE package instead. Do not upload these files there,
or the real site will be hidden from Google.
