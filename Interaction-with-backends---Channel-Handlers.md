### Channels and multichannel tracking

One of the characteristics of trackingHub is that it implements _multichannel_ tracking, that is, it can _send_ the tracking data to multiple _backends_ at the same times. A _channel_ is essentially a _destination for the tracking data_, some system or API where you want to send information as a result of tracking. Traditionally, tracking data from a course has been sent to just one place (think SCORM). The new trends in tracking, mainly xAPI, do not have that restriction. In the case of xAPI, an AP can send data to as many LRSs as it wants or needs. I taking it further, which is what trackingHub does, there is no reason to restrict the tracking to one specific implementation. Sometimes developers need tracking data, but in their own formats, and sent to their custom backends. This does not mean that you should have your course send data to a zillion places at the same time, but one can think of plausible scenarios that multichannel tracking can be useful. For example, the client to whom you are selling access to your content wants xAPI statements set to her LRS directly, but she pays monthly for a certain number of statements, and she wants to remain within her quota. You, on the other hand, want very detailed data about navigation, completions,  timings, etc. so you can analyze it to improve your content. With trackingHub, your course can be sending a few selected statements to the LRS, and a lot more detailed information in a more compact JSON format that gets sent to your custom backend and stored in your database of choice.


### Channel handlers
As mentioned earlier, the implementation details of a specific tracking solution do not belong in trackingHub itself, but in separate extensions. From the point of view of Adapt, they are just extensions. We also call them _Channel Handlers_, a name that just expresses their function in relation to trackingHub, but it is just the same: an Adapt extension that does tracking (following the trackingHub model).

There are two Channel Handlers available: one, called _browserChannel_, is embedded in trackingHub, it is the default, and it is always available. It is very simple, and functionally, except for one exception, it implements all the common tasks that a Channel Handler would need to do. This Channel Handler is somewhat special because it is not implemented as an _external_ extension (just a module).
The other extension is [adapt-tkhub-xAPI](#) for xAPI tracking.

It is relatively easy to clone one extension and modify it to fit your needs. A trakingHub tracking extension can implement one or more of the following functionalities:

- perform the launch sequence
- track events and send messages to the server/backend
- track state:
    - build/update an internal representation of state 
    - load state from the server/backend
    - save state to the server/backend

All are optional -depending on your needs-, but obviously  it should implement at least one, to be of any use.

One important characteristic that derives from the ability of trackingHub to use different tracking extensions at the same time, is that you can take advantage of some functionalities of one tracking extension in another. For example, if you like the state representation that the default browserChannelHandler uses, but you want to _save_ the data to a custom backend of yours, you do **not** need to replicate/copy the code to create/update the same state representation in your code. You can just use the _browserChannel_ (configured to track state), and just implement the _save_ functionality in your extension, because the global state representation is available to all tracking extensions.


### Why not only xAPI

Some may wonder why trackingHub + <other extensions>, instead of just one xAPI extension.

While xAPI is extremely important, and there is a real need to be able to do xAPI tracking from Adapt courses, xAPI is not the only solution for tracking. As SCORM is not the only alternative solution (and it is still very important). We have observed that some developers have a need to do tracking, but they do not necessarily need or want to go with one of the two _standard_ options, SCORM or xAPI. Sometimes all that is needed is a simple backend in Node, Ruby, Python, or whatever, just to receive the tracking data and shove it into a database. 

But, by far, the most important reason not to focus on 'just one xAPI extension' is that in many cases, a robust/complex xAPI solution will **require** 'custom' tracking. Indeed, although xAPI statements can be sent from the browser, in many cases that is not the recommended practice. Tasks like signing statements, or perform more complex processing to generate other statements, etc. will need to be done on the server side. Even if we want to keep communication with the LRS private, or if we do not want the identity of the user to even reach the browser, the way to adress this is a hybrid 'browser + server side' solution. To do that, the transport of tracking data from the browser to the server, can be seen as 'custom tracking'. In Adapt, trackingHub makes it very easy to go this route.

In an xAPI environment, the server is the LRS, and the client is the AP (Activity Provider), but one must not assume that the AP is just the browser side, it can (and in many cases it should) be a combination of browser side + server side.

So even if the ulterior goal is to have an Adapt course be a part of an xAPI environment, being able to implement customized tracking is very useful.

And for those situations in which sending xAPI statements from the browser is a convenient/acceptable solution, the [adapt-tkhub-xAPI extension](#) is useful (and easy to modify to fit your needs, if you do not like exactly how it works).
