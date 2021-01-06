By default, _Jobs_ should grant the appropriate permissions to users out of the box.

You may also give permission for player like `jobs.max.3`, so they could take 3 jobs even if in generalConfig max jobs set to 2.
You may also disable jobs in specific worlds with `jobs.world.worldname`: false, or disallow certain jobs with `jobs.join.jobname`: false

Commands permissions can be found in [this](https://github.com/Zrips/Jobs/blob/master/src/main/resources/plugin.yml) page.

### Newly added/changed permissions
- `jobs.tax.money.[number]` - Used to set tax permission for money
- `jobs.tax.points.[number]` - Used to set tax permission for points
- `jobs.petpay.[number]` - Paying for mypet when a pet doing something. This permission can be denied, and allows minus values.
- Boost permissions can now accepts minus values and sum ups if have multiple boosts
- `jobs.all.vipmaxlevel.[number]` - Allows to specify vip max level for all jobs
- `jobs.tax.bypass` - Bypass permission for taxes
- `jobs.command.leave.[jobName]` - Per job based leave permission
- `jobs.maxblastfurnaces.[number]` - Maximum allowed blast furnaces
- `jobs.maxsmokers.[number]` - Maximum allowed smokers

### From v4.17.0
- `jobs.maxquest.[jobName].[number]` - Ability to specify maximum quest for the players once a day
- `jobs.maxquest.all.[number]` - Specifying max quest for all jobs
