This project follows the scrum methodology, with a one week sprint cycle. At the
end of each sprint (Fridays), the scrum leader will tag a new release following
the [Semantic Versioning][semver] format.

To give the [team][] a chance to review code submissions, please aim to file
pull requests by midday on Thursdays, West African Time (GMT+1). Submissions
filed after may not be included until the next sprint.

Release and snapshot builds can be found in the [eha-lomis S3 bucket][s3].

[semver]: http://semver.org
[team]: https://github.com/orgs/eHealthAfrica/teams/lmis
[s3]: https://shrub.appspot.com/eha-lomis/

## Tagging

> Notes for the scrum leader

1. Create a `git tag` with the current version:

    ```bash
    v=`node -e "var v = require('./package.json').version; console.log(v);"`
    git tag --message "Demo `date +%Y-%m-%d`" "v${v}"
    ```

2. Merge `develop` into `master`
3. Increment minor in preparation for the next sprint:

```bash
grunt release[:[patch|minor|major|build|git]]
```
[Usage][]

Note, this will also automatically push to `origin`.

[1]: https://github.com/eHealthAfrica/LMIS-Chrome/wiki/Releases#tagging
[usage]: https://github.com/vojtajina/grunt-bump#usage-examples