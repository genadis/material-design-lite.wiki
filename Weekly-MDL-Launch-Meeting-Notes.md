## April 23, 2015
- current status
  - grid mostly done
  - most templates rewritten to use grid (5 from Hannah’s mocks, 1 of our own design)
  - surma worked on first page of microsite
  - sergio/addy working on big backlog (lots of bugs coming from Jonathan as he builds out  new site using MDL)
  - refreshed docs from Dave
- key prios for next 2 weeks [addyo]
  - finish grid
  - finish templates
  - bug backlog
  - microsite + docs
  - keep testing/find problems
- typography and global styles [sergio]
resets
  - margin, padding
  - mdl-typography
- site design and templates update [hannahs, addy]
  - finished first round of mocks for microsite, tweaking more
  - microsite work can follow current mocks
  - new text-based template coming
- hosting update [surma]
  - using Ewa’s infrastructure, making pages look like Hannah’s mocks
  - should add a deployment task to gulp.js file
- docs update [dgash]
  - updated menu comp (changed from drop-down menu)
  - wrote progress comp doc, delivered to master
  - two items above address four GH issues
- outreach update [mattgaunt]
  - WSK & MDL Slide deck (Need a mental refresh on both)
  - Will send round for review
  - how to pitch MDL?
  - Addy: we should have a placeholder page to let people know MDL is coming soon
- naming update [marccohen]
  - hopefully closing in on approval today/tomorrow=
- other items
  - Are external contributors happy with level of access to docs? need more? (no concerns raised)
- new action items
  - update project plan to reflect new timeline [marccohen]
  - update your items [all]

April 16, 2015
- revised launch plan [addyo]
  - launch date pushed to post-IO in early June to avoid
  - confusion over a double launch
  - WSK mini-launch distracting attention from MDL full launch
- current status
  - P0 issues review [addyo]
  - https://github.com/google/material-design-lite/milestones/Release%20RC1
  - considering a triage/bug bash later
- key prios for next 2 weeks [addyo]
  - Templates: grid, TechStop-like template, product template, responsiveness
  - Grid: continue prototyping, aim to ship an alpha we can use. Collab with UX/Polymer? Try to get a review session in soon (Monday/Tuesday)
  - Setup triage date for P0 bugs
  - I/O: maybe draft some slides. probably a good idea.
- Demos
  - Grid demo [sgomes]
  - Templates [surma]
- site design and templates update [hannahs]
  - Let’s get all feedback to Hannah before Tuesday
  - Aim to have final mocks by end of next week
- hosting update [ewag]
  - We have deploy task now!
- outreach update [mattgaunt]
- MDL at I/O. Announcement.
- naming update [marccohen]
- Also available now https://sites.google.com/a/google.com/wsk/mdl 
- new action items
  - update project plan to reflect new timeline [marccohen]
  - update your items [all]

## April 9, 2015
- [project plan](https://docs.google.com/spreadsheets/d/1yGcooX7ncPVzG_smSk1EJau3Wseud9I92SnxRLvaJh0/edit#gid=1689713902) [marccohen]
  - please help crowdsource
  - prios, dates, assignees, what’s missing?
- release target update [addyo]
- P0 issues review [addyo]
  - https://github.com/google/material-design-lite/milestones/Release%20RC1
- naming update [addyo]
- key prios for next 2 weeks [addyo]
- docs update [dgash]
- outreach update [mattgaunt]
- hosting update [ewag]
- site design and templates update [hannahs]

#### Action Items for next week
- Test things out plz [all]
- finish open sourcing launchcal [addyo]
- s/wsk/mdl/ [addyo]
- get official buy-in on name (in writing) from UX lead [addyo]

#### Focus areas:
- Sergio: Grids
- Surma: Templates
- Addy, Brian, Mike, Jason: polish, bug fixes, Greenhouse, site.

## April 2, 2015
- release target update [addyo]
- P0 issues review [addyo]
  - https://github.com/google/material-design-lite/milestones/Release%20RC1 
- naming update [marccohen]
  - conditional approval pending MD marketing buy-in
  - working w/ RomanN to finalize
- key prios for next 2 weeks [addyo]
  - responsive grid/breakpoints [gomes]
  - templates [surma/hannah] - see Hannah’s mocks shared via mailing list
  - mocks for Greenhouse [surma]
    - GH using angular, how to reconcile MDL w/ angular?
  - UX bugs from Hannah’s review, good x-ref bugs w/ latest build [hannah]
    - gomes: layout tests broken, try to fix next week
- docs update [dgash]
  - Dave’s initial docs PR landed
- outreach update [mattgaunt]
  - spoke w/ PeteL & PaulK
  - edited getting started guide
  - two sandbox talks: WSK + MDL
  - work w/ Ewa on how to integrate w/ WF
  - waiting for budget approval for contractor to do WF designs (PaulK)
  - Matt to work publicizing/promoting plan
- theming ui update [sgomes]
  - done, should work X-browser
  - have a few additional features to consider
- hosting update [ewag]
  - static site (swing), not sure where hosted (likely GH pages or WF)
  - initial implementation changes work flow somewhat
  - minor bug w/ refs to images
- testing update [surma]
  - tests mods to make due to API changes
- site design and templates update [hannah]
  - two sets of mocks: templates & site
  - doing as many templates as possible over next few days

#### Action Items for next week
- project plan [marccohen]
- Marc to push through MDL name w/ Roman
- Addy to share ewag’s PR w/ mailing list, make sure team is comfortable w/ work flow change
- simpler comp page redesign [hannah]

## March 26, 2015
- P0 issues review [addyo]
https://github.com/google/material-design-lite/milestones/Release%20RC1 
- release target
  - ideally an RC for internal use in mid-April (web tempates, user guides, site in decent shape w/ demos, snippets, and downloadable assets)
  - external release in late April
- naming update [marccohen]
- docs update [dgash]
- theming ui update [sgomes]
  - Done! :)
- hosting update [ewag]
- testing update [surma]
- Addy: Hannah coming back to spending 80% on MDL, will focus on generating mocks, new icon/logo for project and updated site theme for Ewa’s work
- demos
  - dockerized deployment [crhyme]

#### Action Items for next week
- Marc to get a room :)
- Marc to bring some sort of project plan
- Ewa to present the hosting plan

## March 19, 2015
- regular (weekly) meeting to make sure we hit launch goals
  - bi-weekly thurs AM meeting cancelled
- High-level walkthrough of the release plan [Addy]
- A Jekyll scaffold would let us start integrating docs + demos. Is this something we agree is useful? Anyone interested in taking this on? [Ewa]
- Update on testing from Surma
- Demo of the new theme builder prototype from Sergio
- Update on codebase/issues health from Addy

#### Action Items for next week
- marc to add surma to wsk-eng [DONE]
- Marc: make sure every item has an owner, resolve question marks [mostly DONE]
- Ewa: plan for hosting/site by next meeting [DONE]
- Addy to triage & assign P0 issues [DONE]
