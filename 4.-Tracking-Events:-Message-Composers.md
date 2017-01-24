Another functionality that a trackingHub tracking extension might want to implement is _tracking events_. With this, we refer to the act of notifying (the backend) what is happening (what the user is doing) as she is doing it.

In an Adapt course, various events (from Adapt, extensions, components...) are triggered as the user interacts with the content. Currently, trackingHub by default only tracks a few events, but they are sufficient to get fairly detailed information about navigation and completion, as the user goes through the course.

When an event happens in Adapt, we get enough information to know exactly _what_ has happened, and _where_ it has hapened. The content already has information about _who_ is using the course and is triggering all these events. So, we have the basic data we need to track an event: who, what happened, where (or, equivalently, in xAPI parlance: subject, verb, object).

The thing is, we have the data, but how do we express it? we want to create some kind of message that has all that information, and that we can send to an API endpoint. How we _compose_ that message is totally arbitrary: it could be a simple string, it could be a simple object that we will send as a json string, etc. In the particular case of xAPI, that format is very well defined, it is a statement, and we have to abide by the prescribed format if we want the endpoint (LRS) to accept it. In a custom solution, we can express the message however we want.

The fact is that at some point we need to create messages that will be sent to the backend. In trackingHub tracking extension, this functionality is placed in a separate module called a _Message Composer_. It is important to realize that a _message composer_ is part of the channel handler, but we put it in a separate file/module because its function is well defined and could be relatively big, so keep it outside of the main code of the channel handler, so it does not become too unwieldy. 

The function of a message composer is quite simple: to compose messages corresponding to each type of event that we want to track.

The _reference_ message composer, shipped with the _browserChannelHandler_ (the _default_ channel handler for trackingHub) is called `jsonMessageComposer.js`. It expresses the information about an event as an object. 

If a channel handler is tracking events, when it receives an event, it asks the message composer to compose the message corresponding to that event, and it just then _delivers_| the message to the backend. It may happen that the message composer does not know how to compose a particular message. This does **not** cause an error: the composer returns null, and the channel handler will not attempt to deliver a null message. 


## In the code...

Currently, trackingHub by default only tracks a few events, and they are specified at the very beginning of `adapt-trackingHub.js`:

    _TRACKED_MSGS: {
       Adapt: [
        'navigationView:preRender',                    // opened course
        'router:menu',                                 // visited menu
        'router:page',                                 // visited page
        'assessments:complete',
       ],
       course: ['change:_isComplete'],
       components: ['change:_isComplete'],
       contentObjects: ['change:_isComplete', 'change:_isVisible' ]
    },

But even with only these few, we get fairly detailed information about what the user is doing. 

It is possible to _ignore_ some of these events, and also to make trackingHub listen and react to other events not in this default list.

What trackingHub does is quite simple: it sets up a listener for each of the events we want to track, and that listener always calls the same function: `dispatchTrackedMessage`. This function will just loop through all the active channels, and ask _each_ one to process the event (calling the function `processEvent` in the corresponding channel handler). Since it is possible to configure what events to ignore _per channel_, even on channels of the same type we can _filter_ which events will be acted upon in each channel. For example, you can configure two xAPI channels that send xAPI statements to two LRSs, in one LRS you can gather all statements corresponding to all events, and in the other you could gather just some events (e.g. course completion).

A message composer is quite simple. It has to implement a function called `compose`, which is what the channel handler will call. Beyond that, the specific _composing_ can be implemented any way you want. Normally, in the `compose` function itself you would set up any data that is common to all messages, and then call _specific composing_ functions depending on the event, to extract/format the rest of the information you need for the message. The way it has been done is with some simple introspection: from the source and name of the event, we derive a valid function name, and that is the specific function to call, if it exists.

There is another function called `addCustomComposingFunction`, that should be added to any message composer. [Note: this function should be moved to adapt-trackingHub.js, it is always the same!]. This tiny function is available so **any external code** (be it a tracking extension, another extension, a component, etc.) can _add_ specific composing functions. This function, along with the function `addCustomEventListener` in `adapt-trackingHub.js` are intended to make trackingHub extensible. The idea is that an external element, for example a component, can tell trackingHub to listen for specific events **and** it can tell trackingHub which function to use to compose the message corresponding to those events. This way, any plugin developer can integrate customized tracking of her/his plugins into trackingHub. This can be particularly useful for components.

Note that it is not necessary to implement event tracking in your custom channel handler, if you do not need it. If you only need to store/load data about the progress of users on the course, and you do not care about when they go to a menu, to a page, when they complete a component... then, there is no need to worry about event handling or message composing.

We are hoping to be able to provide examples of how to do this at some point (soon, hopefully).
