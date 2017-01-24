The adapt-trackingHub extension is built upon a set of concepts about _tracking_ the progress of a user through an Adapt course, and it does some specific type of tracking. But more importantly, it establishes a _tracking infrastructure_ that makes it fairly easy to develop other custom tracking extensions for Adapt. Also, one of the goals of trackingHub is to allow different tracking extensions to be working at the same time.

Along with trackingHub v0.2.0, we are releasing a [separate tracking extension](#) that implements xAPI tracking.

Here is an overview of ideas that come to mind when thinking about _tracking_, and then we will get into how trackingHub approaches them. There might be some references to SCORM, because that is the _tracking environment_, so to speak, that everybody knows and can relate to.

In general, we might want to **keep track** of two types of things as a user goes through an Adapt course:

- Events, as they happen. This is the idea of streams of activities, very much embodied in xAPI 
- The _state_ of the user in a course (also called _progress_).


Additionally, the user that is using the course must be _identified_ somehow, because -normally- we want to know to whom belongs particular pieces of tracking data. Even if we were doing _anonymous_ tracking (which is useful in some cases), we want to tie actions and state to particular users, even if they are identified by a random uuid stored in a ceookie, for example. This means that the course content needs to somehow get the identity of the user who is using the course. This should be done early, when the content is being launched. In some cases, it is also necessary to get -at that early stage- additional information that the content might need for tracking.

Of course the tracking data must be sent somewhere for storage and/or further analysis. We can use the general term _backend_ to refer to a generic _place_ where the data are sent. It can be useful to be able to send data to more that one backend at the same time.

With trackingHub, we make those different areas a little more explicit by giving them names, and/or delimiting where their code goes. That way, we can have a is a consistent approach to developing tracking extensions for Adapt.

So, a tracking extension that follows the model set forth in trackingHub revolves around those ideas:

- Interaction with backends: Channels and Channel Handlers
- User identity: the Launch Sequence
- Tracking events: Message composers
- Tracking _progress_: State representation, saving and loading

Such an extension, as we will see, need not implement all aspects (the last 3 points), only the ones it needs.
