#Version 1

##Feature list (core)
* Create surveys.
* Import surveys from old formhub.
* Answer surveys from TBD service (hopefully not ODK Collect).
* Constraints! (Database type constraints, logical constraints, etc).
* Probably some amount of data processing (just how much TBD, could offload to a separate service).
* Associate submission with location.
* Ability to refer to location data from earlier submissions.

##Feature list (icing on cake)
* Have surveys imported from old formhub still be usable.
* Use Revisit's API to refer to location data (and probably offload all location-based stuff to it).

##Concerns
* Modularity -- to what extent should each unit of functionality try to be agnostic of the others?
* How much offline capability is necessary? This could introduce tight coupling between the back-end and the front-end.
* What do we do about visualization?

##Up in the air
* Which language to use.
* Which framework to use.
* Whether to use an ORM.
* How much (if anything) should be done client side?