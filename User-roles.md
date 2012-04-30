User roles/types identified so far

## System Administrator ("Dave")
* Same essential functionality as Instructor
* Additional "View as other user" functionality - useful for debugging
* Extra admin functionality would be added later...

## Instructor ("Sue Milne")
* Accesses full business functionality (e.g. upload/view/try assessment, view/try demo assessments, create assessment deliveries, do stuff with results, ...)
* Self-registration of accounts. No admin approval required
* Authentication: login form (login ID/password)

## Anonymous ("Random Surfer")
* Provides partial functionality of system (e.g. view/try demo assessments)
* Can create Instructor account at any time
* May provide additional anon functionality later (e.g. upload/try my assessments) but probably makes sense to encourage people to create accounts.

## LTI Candidate ("Blackboard Student")
* Only has access to attempt the assessment specified within the LTI launch data
* White-listed access to resources within assessment (determined by CP manifest) in order to prevent candidate accessing QTI sources etc.
* Candidate has no other access to system
* NB: A single person may end up becoming more than one candidate within the system. This is not a bug!

## Non-LTI Candidate
* Similar to LTI candidate, but would be given access to a single assessment without going through LTI, probably with restricted functionality.
* Do we actually need this?