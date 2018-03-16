### Tagging a release

Use an annotated tag when tagging a release.  Do this from the command-line with, e.g., `tag -a v1.12-dev.0 -m "version 1.12-dev.0"`.  This will make git describe output look nicer.  The GitHub interface appears to create lightweight tags.

### Upload a release asset with curl

Look up the release via, e.g., https://api.github.com/repos/Clozure/ccl/releases/tags/v1.11. Find the "upload_url" from the returned JSON, and use it as as follows (where $asset is the file to be uploaded);

    curl -v -X POST "https://uploads.github.com/repos/Clozure/ccl/releases/6037385/assets?name=$asset" \
      --data-binary @$asset -H "Content-Type: $(file -b --mime-type $asset)" --user xrme

