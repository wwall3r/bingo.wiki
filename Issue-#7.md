# [#7](/wwall3r/bingo/issues/7) - Objective Pack

I don't like overloading the term 'set' as that has specific meaning in computer science. However, in this case it is consistent. The objectives will not be repeated in the 'objective pack'. Alternatives for the collection:  module; kit; deck; collection; bundle, package, pack, set

# TODO:
* Define the use cases.
  * Creates a pack - Who?
  * Packs are added queried to add objectives to games.
  * Draft a pack.
  * Publish a pack.
* Figure out how to do an RLS for the 'published_at' criteria for everyone being able to read.

# Database
* objective_packs - the table containing the id, label, description, owner, created, updated, deleted
* objectives_objective_packs - association table between objectives and objective_packs.