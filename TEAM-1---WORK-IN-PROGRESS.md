# Work documentation of Team 1 of the privML Software Project
## Dates
 - "Daily" Scrum Meetings every Tuesday at 9:00 AM [here](https://fu-berlin.webex.com/fu-berlin/j.php?MTID=mc072a8eeeacbdcbd9971e7a8a63364f3) and every Thursday at 12:00 PM [here](https://fu-berlin.webex.com/fu-berlin/j.php?MTID=m05cbdbcca1d18626472f8c0a41273a87)
 - Sprint Review & Planning every even calendar week on Wednesday at 12:00 [here](https://fu-berlin.webex.com/fu-berlin/j.php?MTID=m08efac92580ffa62f05024b0b2875ee2)
-----------------------------------------
## Literature
 ... some links


------------------------------------------
## Protocols
### Daily Sprint 20.05.2020
* PR of last sprint
    * Should we merge directly to the pr branch or make a PR?
    * Commit directly to branch
    * Marisa already started fixing Franziska's requested changes
    * Little changes requested from jury and milos
    * Everybody fixes their own work? YES
    * Marisa and Claas will discuss the specific changes of Marisa's work

* Installing via setup.py did that work for anyone? (import error)
    * marisa did the imports as in ART
    * importing modules works normally like that
    * create an issue

* Actions And branches?
    * call the branch only team1?
        * noboddy can push on overlapping branch names
        * so no.
    * create different branches for sprints
    * running tests for every branch?
        * might be annoying for team2
        * can't they than just ignore the tests?
        * tests take a really long time (since attack models are trained)
        * Milos will look into that

* Assigning Issues/Work    
    * Little Tasks:
        - [ ] Create team1sprint3 branch -> @marisanest
        - [x] Create Wiki Page for work documentation and literature
        - [ ] fixing setup.py -> issue
        - [ ] create seperate webex room -> @blauertee
        - [ ] github actions and branches -> @budmil
    * Issues:
        - See assignments in the issues
        - privacy score calculation should happen in the metrics class
             - visualisation as in [here](https://github.com/privacytrustlab/ml_privacy_meter) should be possible
        - Two many issues about MIA on Single data points?
             - Nah ... just close all of them with one PR
        - reworking modelcard info will also require adjustments in the notebooks
        - writing all the texts for the README
        - renaming `model_card_info` 
             - not that important
        - metrics output as json
             - goes to the metrics class
             - only calculate that once, because these values do not changes
             - 


----------------------------------------

## Open Questions
 ... some questions