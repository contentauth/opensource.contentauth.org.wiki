These are notes on developing docs and using the site.

## Adding an external md file to docs

The site includes markdown files from a number of other repos in the contentauth org.  

The `remote-docs.json` controls the `fetch-readmes.js` script and `sidebars.js` that puts the doc into the sidebar nav. Add entries such as the following:

```
    {
      "repo": "contentauth/c2pa-c",
      "path": "docs/selective-manifests.md",
      "dest": "docs/c2pa-c/docs/selective-manifests.md",
      "sidebar": {
        "category": "c2pa-c",
        "label": "Selective manifest construction",
        "order": 6
      }
    },
```

IMPORTANT: If this is the first time you included a file from this repo, manually create new `<repo_name>` sub-directory of `/docs` per above.  If you don't do this, the local build will fail.

If you need to get the README from a branch other than `main`, add a `branch` property like this:
```
"repo": "contentauth/repo-name",
"path": "docs/name-in-repo.md",
"branch": "name-of-your-branch"
```

Run the script: 
```
npm run docs:fetch-readme
```

Then run `npm start` as usual to run site locally.
