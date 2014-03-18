This project follows the scrum methodology, with a one week sprint cycle. At the
end of each sprint (Fridays), we'll tag a new release, which follow the
[Semantic Versioning][semver] format. Therefore, at the end of the week:

1. Create a `git tag` with the current version
    * The canonical method to retreive the current version is:

          ```bash
          node -e "var v = require('./package.json').version; console.log(v);"
          ```
    * Run

          ```bash
          git tag --message "Demo `date +%Y-%m-%d`" v[version]
          ```
2. Merge `develop` into `master`
3. Increment minor in preperation for the next sprint:

      ```bash
      ./scripts/version.js minor
      ```

[semver]: http://semver.org
