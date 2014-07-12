Related to the description of the [different modes](https://github.com/FirstLegoLeague/fllscoring/wiki/Deployment-scenarios-and-communication) of the application, we identify several use cases. This page describes the use of the applications for these use cases. 

# Users
Two main user are identified: referees and scorekeepers.
## Referees
Referees are present at table 

#Referee options
When starting the app in 'Referee' mode, the referees can choose from three different scenarios:
## Calculator mode
In this mode the referee uses only the app to calculate the score using the scoresheet. In this scenario there is always the need for paper forms, in order to trace back scores. This mode is only intended to calculate scores from paper forms. It is the most basic operational mode and does not transfer scores to other devices and does not store them for future use.
** Requirements **
* No need to select team, round, referee, etc
* Empty form
* No signature required
* Resulting score is noted on a paper form.
** Workflow **
* Start referee app
* Select calculator mode
* Empty form with 'live' calculation
* Reset form
**Features**
* Set 'empty or default' values for form

## Local referee mode
In this mode the referees use the app to record the scores. The data is not trans
**Requirements**
* Select teams, select rounds, select table, select referee (results form scorekeeper mode)
* Record the time of submission

**Workflow**
* Start referee app
* Select local referee mode
* Check if setup data is present, if not provide link to scorekeeper mode (referees, teams, tables, rounds)
* Select referee
* Open form
* Per match:
  * Select team, round, table
  * Fill form
  * Press submit button
  * Present summary (score, team, referee, time, table)
  * Sign form if okay, if not adapt (signature will be removed

**Features**
* Set 'empty or default' values for form






