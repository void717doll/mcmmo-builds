# mcMMO builds

[download the latest jar](https://github.com/void717doll/plugins/releases/latest) or [browse previous versions](https://github.com/void717doll/plugins/releases).

the [workflow](.github/workflows/mcmmo.yml) builds [mcMMO](https://github.com/mcMMO-Dev/mcMMO) once with its upstream maven settings. the release tag and filename use the version inside the jar. for example, tag `2.3.004-SNAPSHOT` has `2.3.004-SNAPSHOT.jar` under assets. another build of the same version replaces the jar and updates the notes.

every day at 08:17 utc, the workflow checks paper, purpur and folia for minecraft releases at or above mcMMO's minimum api version. the release notes list those versions. server compatibility is untested.

to build manually, open [build mcMMO](https://github.com/void717doll/plugins/actions/workflows/mcmmo.yml) and select **run workflow**.
