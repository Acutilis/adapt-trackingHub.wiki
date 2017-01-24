One of the tasks that a trackingHub tracking extension might want to implement is what we call the _launch sequence_. The main purpose of the launch sequence is to obtain a piece of data that somehow identifies the user, or is tied to the identity of the user. Additionally, during this phase, the content might obtain other pieces of data that might be needed to set up the communication with the backend etc. Obviously, if you do not need to relate tracking data to specific users/browser, you do not need to worry about the launch sequence.

The launch sequence is very relevant -for example- in the adapt-tkhub-xAPI extension, because it is essential to have a user identity to properly construct a statement. This extension implements four different _launch sequences_, and might implement more in the future.

When using only the (default) browserChannel extension (which, presumably, would rarely be the case), there is a dummy launch sequence, because the identity of the user does not matter, as it is implemented.

When the course uses more than one tracking extension, **only one** should perform the launch sequence (this is controlled with the boolean configuration setting called `_isLaunchManager`). Indeed, for a _session_ (generically speaking) we would get the identity of the user who is using the course from **one** place.

It is important to note that trackingHub tries to implement some sharing of data between different tracking extensions. In the case of user identity, the launch sequence implemented by an extension should provide that identity information to trackingHub, so other extensions can use it. For example, in the browserChannelHandler, this is very naively done:
    `Adapt.trackingHub.userInfo.mbox =  'mailto:somebody@example.com';`

(as mentioned, it is a dummy implementation, it just hardcodes an identity, because in reality, the browserHandler would never be the _launchManager_). In any case, the identity is available to other extensions.

TrackingHub does not prescribe the format of the identity information. If you want to develop a custom tracking extension and you intend to use it with some other extension that will perform the launch sequence, you should check the source code of that other extension to see how it saves the user identity information.

To relate this to SCORM, we can see there are some similarities, but this is all so _transparent_ that we never think of it as a distinct _phase_ or _sequence_. Indeed, by virtue of being launched by the LMS (where the user is logged in), the identity of the user is implicitely known in the SCO. Furthermore, the SCO must search for the SCORM API (provided by the LMS), in other words, it must obtain some additional information about how to communicate with the LMS. Furthermore, SCO is required to make some specific call to the API to initiate communication. Also, the SCO can obtain data (user identity data and many other things) by calling the API.


### In the code...

In `browserChannelHandler.js` the functions related to the launch sequence are clearly marked. 
At the end of the launch sequence, the extension must trigger the event 'launchSequenceFinished'. TrackingHub will be listenting for this event so it knows when to continue. It is necessary to do this with an event because you should always assume that the launch sequence might involve asynchronous calls. You can see this in the adapt-tkhub-xAPI extension, where at least one of the launch sequences implemented involves calls to external servers.
