# Search OxHeart documentation

Send a GET request to https://oxheart.moomoo.games/.well-known/search?q={query}
with a URL-encoded keyword or question (1 to 256 characters).
The default is the latest release. Use &version=1.2 for a specific minor version.
See [published versions](https://oxheart.moomoo.games/versions.json).

[Example search for saving progress](https://oxheart.moomoo.games/.well-known/search?q=save%20progress)

Results are Markdown with links to the relevant sections. Request any page
with Accept: text/markdown for its Markdown source. Invalid queries return 400.
