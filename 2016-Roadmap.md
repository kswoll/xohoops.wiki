For a variety of reasons, development on XoHoops has been somewhat stagnant.  In large measure, that's because:

* Our codebase had evolved to a point where it has become difficult to maintain.
* We had been depending on ESPN for our stats.  The quality of ESPN's stats is rather shockingly terrible.  Often they will have whole games that are complete garbage when it comes to the play by plays.  (i.e. missing a quarter's worth of plays)

Going forward we have plans to tackle both of those problems.

* The monolithic complexity of the existing codebase will be reformed such that different areas of the app (user management, mail, forums, etc.) will be broken apart into encapsulated projects that will be much easier for us to maintain.  For the techies out there, we are moving towards a more [service-oriented architecture](https://en.wikipedia.org/wiki/Service-oriented_architecture).
* That transition will allow us to modernize our codebase in piecemeal chunks so that we can bring improvements to the underlying infrastructure one step at a time.  (doing so enmasse was proving to be prohibitive)
* We have moved to NBA.COM which provides both a far better API and the quality of their data is dramatically improved, requiring far less fixups that have currently been occupying a significant amount of our time that could be better spent improving XoHoops.

Therefore, our roadmap for the year is as follows:

* Split out encapsulated sections of our app into a modern codebase
  * User Management
  * Mail
  * Forums
  * Eventually, we hope to have our entire backend completely rewritten such that our existing codebase is strictly front-end.
    * This means the existing UI will largely appear as it does today.  So don't expect too much by way of visual improvements in the near-term.  Long-term, however, this will give us the infrastructure to improve the product more quickly both because we can start using more modern technologies and the overall complexity of the system will be intrinsically reduced.  (more encapsulation leads to less spaghetti logic)
* Completely move over to NBA.COM as a stat provider.  
  * This is actually well underway, and we've already recreated all the stats from the last two years using this strategy.
  * Furthermore, we have a much better system in place for soliciting contributions from _you_ to help us keep this ball rolling.