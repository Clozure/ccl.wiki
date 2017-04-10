### Upload a release asset with curl

Look up the release via, e.g., https://api.github.com/repos/Clozure/ccl/releases/tags/v1.11. Find the "upload_url" from the returned JSON, and use it as as follows (where $asset is the file to be uploaded);

    curl -v -X POST "https://uploads.github.com/repos/Clozure/ccl/releases/6037385/assets?name=$asset" \
      --data-binary @$asset -H "Content-Type: $(file -b --mime-type $asset)" --user xrme

