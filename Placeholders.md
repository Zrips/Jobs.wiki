This page is slightly outdated, you can find the most recent version here: <https://www.zrips.net/jobs/placeholders/>

For this you will need **PlaceholderAPI** plugin which can be found at https://www.spigotmc.org/resources/6245/

In addition to pre built placeholdrapi placeholders for Jobs plugin, now its have its own placeholders. Keep in mind that you can always check all possible placeholders ingame with **/jobs placeholders** command or even check what it would return with **/jobs placeholder parse %jobsr_user_id%** command.

To target a player using the Jobs plugin (For guis, commands, etc) use: [player]

**%jobsr_user_id%** - Will display players id as its been used in database.

**%jobsr_user_bstandcount%** - Displays users brewing stand count

**%jobsr_user_maxbstandcount%** - Displays users max amount of brewing stands

**%jobsr_user_furncount%** - Displays users furnaces count

**%jobsr_user_maxfurncount%** - Displays users max amount of furnaces

**%jobsr_user_smokercount%** - Returns the current smoker count

**%jobsr_user_maxsmokercount%** - Returns users max amount of smoker

**%jobsr_user_blastcount%** - Displays the current blast furnace count

**%jobsr_user_maxblastcount%** - Displays users max amount of blast furnace

**%jobsr_user_doneq%** - Displays amount of quests user finished

**%jobsr_user_dailyquests_pending%** - Returns the pending quests amount.

**%jobsr_user_dailyquests_completed%** - Returns the completed quests.

**%jobsr_user_dailyquests_total%** - Displays the user total amount of quests.

**%jobsr_user_quests%** - Returns the user current available quests from jobs separated with comma `,`.

**%jobsr_user_seen%** - Displays time from last time user have been seen

**%jobsr_user_totallevels%** - Returns total amount of levels user has. This adds all jobs levels player currently is in

**%jobsr_user_issaved%** - Returns true/false if player data is saved into database from last save batch

**%jobsr_user_displayhonorific%** - Displays honorific which can be shown into chat depending on players current jobs

**%jobsr_user_joinedjobcount%** - Displays amount of jobs player is currently in

**%jobsr_user_jobs%** - Returns all jobs the player have separated with comma "job1, job2 .."

**%jobsr_user_points%** - Returns current points amount

**%jobsr_user_points_fixed%** - Returns current points amount in fixed value

**%jobsr_user_total_points%** - Returns total points amount

**%jobsr_user_archived_jobs%** - Displays users archived jobs amount

**%jobsr_maxjobs%** - Returns max jobs player can join. If player object is not accessible then max jobs count will be returned as defined in config file.

**%jobsr_total_workers%** - Returns total workers from all jobs.

## Complexed placeholders
**%jobsr_user_boost_(jname/number)_(money/exp/points)%** - Returns bonus amount from particular job and particular type. In example %jobsr_user_boost_miner_money% will return money bonus amount for miner job for that player

**%jobsr_user_isin_(jname/number)%** - Returns true/false is player is in particular job

**%jobsr_user_job_(jname/number)%** - Returns the player job

**%jobsr_user_canjoin_(jname/number)%** - Returns true/false if player can join that job. This includes check of total jobs player is currently in and will result in false if he has max allowed jobs already.

**%jobsr_user_jlevel_(jname/number)%** - Returns Job level player has for particular job. Keep in mind that (number) represents number from players current jobs not from all jobs, so number 1 can result into Hunter even tho first job in config file is Miner.

**%jobsr_user_jexp_(jname/number)%** - Returns current exp amount from current jobs level

**%jobsr_user_jexp_rounded_(jname/number)%** - Returns the player's current rounded experience amount from job

**%jobsr_user_jmaxexp_(jname/number)%** - Returns max exp needed for current jobs level

**%jobsr_user_jmaxlvl_(jname/number)%** - Returns maxlvl for job

**%jobsr_user_jtoplvl_[jname/number]_[number]%** - Returns the user top level of a job

**%jobsr_user_archived_jobs_level_(jname/number)%** - Displays users archived jobs level

**%jobsr_user_archived_jobs_exp_(jname/number)%** - Displays users archived jobs experience

**%jobsr_user_title_(jname/number)%** - Returns the user title from job

**%jobsr_limit_(money/exp/points)%** - Returns players limit for particular economy type

**%jobsr_plimit_(money/exp/points)%** - Returns players payment limit for particular economy type

**%jobsr_plimit_tleft_(money/exp/points)%** -Returns players payment limit left time until reset.

**%jobsr_totalplayers_(jname/number)%** - Returns total workers from particular job

**%jobsr_name_(jname/number)%** - Returns jobs real name

**%jobsr_shortname_(jname/number)%** - Returns jobs short name

**%jobsr_chatcolor_(jname/number)%** - Returns jobs chat color

**%jobsr_description_(jname/number)%** - Returns jobs description

**%jobsr_maxdailyq_(jname/number)%** - Returns jobs max daily quest amount

**%jobsr_maxlvl_(jname/number)%** - Returns jobs max level

**%jobsr_maxviplvl_(jname/number)%** - Returns jobs max vip level

**%jobsr_maxslots_(jname/number)%** - Return jobs max slots

**%jobsr_bonus_(jname/number)%** - Returns jobs bonus from dynamic payment feature