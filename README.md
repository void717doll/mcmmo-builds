# mcMMO builds

[download the latest jars](https://github.com/void717doll/plugins/releases/latest) or [browse previous builds](https://github.com/void717doll/plugins/releases).

choose the jar for your minecraft version under **assets**. the release table shows which servers list each version. paper, purpur and folia share the same jar for a given version. the workflow does not test server compatibility.

each run publishes a release if at least one jar builds. failed versions appear as unavailable.

## build schedule

the [workflow](.github/workflows/mcmmo.yml) checks for new releases daily at 08:17 utc and builds from the latest upstream source. it skips previews and versions below mcMMO's minimum api version.

to start a build manually, open [build mcMMO](https://github.com/void717doll/plugins/actions/workflows/mcmmo.yml) and select **run workflow**.
