By default, _Jobs_ should grant the appropriate permissions to users out of the box.

You may also give permission for player like `jobs.max.3`, so they could take 3 jobs even if in generalConfig max jobs set to 2.
You may also disable jobs in specific worlds with `jobs.world.worldname`: false, or disallow certain jobs with `jobs.join.jobname`: false

Commands permissions can be found in [this](https://github.com/Zrips/Jobs/blob/master/src/main/resources/plugin.yml) page.

### v4.16.4
- `jobs.maxquest.[jobName].[number]` - Ability to specify maximum quest for the players once a day
- `jobs.maxquest.all.[number]` - Specifying max quest for all jobs
