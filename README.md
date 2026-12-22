# mcMMO builds

download [mcMMO](https://github.com/mcMMO-Dev/mcMMO) jars for minecraft versions listed by paper, purpur and folia.

1. sign in to github and open [build mcMMO](https://github.com/void717doll/plugins/actions/workflows/mcmmo.yml).
2. open a recent run and find **artifacts**.
3. download the zip for your minecraft version and server, then extract the jar.

artifacts expire after 7 days. each minecraft version gets one jar. the server names show which projects list that version. the workflow does not test the jar on a running server.

## build schedule

the [workflow](.github/workflows/mcmmo.yml) checks for new releases daily at 08:17 utc and builds from the latest upstream source. it skips previews and versions below mcMMO's minimum api version.

to start a build manually, open **build mcMMO** and select **run workflow**.
