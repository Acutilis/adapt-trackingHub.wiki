We call _state representation_ or _state_, for short, to an object that contains information about the progress, or actions, of a user through a course. This is deliberately vague, because _state representations_ are totally arbitrary.

To relate it to something that pretty much any developer will be familiar with, this is analogous to the _suspend data_ in SCORM (see _serializations_ in Spoor). In SCORM, the amount of data we can save to the LMS is constrained, there is a hard limit on the amount of data that can be saved, and therefore the _state representation_ that SCOs end up using is fairly compact, usually using 0s and 1s in a string to indicate completion of slides/blocks/whatever. 

But custom tracking does not need to have that limitation, that is why we say that a state representation is arbitrary, it is whatever the developer needs it to be.

It is impossible to come up with a representation of state that satisfies all needs, so trackingHub does not even try to prescribe how to represent _state_. It just has a generic `_state` object which is shared with the different tracking extensions, so they can add whatever state representation they need. Channel handlers are not required to manage any state representation if they do not want to.

In essence, trackingHub has a `_state` object. Each channel handler may add a key, whose value is an object (whatever state representation it wants to create). For example, the default _browser channel handler_ adds the  'basic' key. You might create a channel handler that uses the key 'myCustomCH1' to store its own representation of state. The `_state` object in trackingHub would be:

```
_state: {
     'basic': { ... },
     'myCustomCH1': { ... }
}
```

As you can imagine, this is a convention, and channel handlers are expected to behave. In any case, you are in control of what tracking setup you want in your course.

There are three essential functions that a channel handler can (but is not required to) do with respect to _state_ representations:
- Create/Update a state representation
- Save the state 
- Load the state

It is important to note that these functionalities are independent. One important **convention** is that if a channel handler implements Save state functionality, it should savee **the whole** state representation. In fact, in the configuration of a channel we can control if the channel handler for that channel should manage the state, should load the state (from that channel) or should save the state (to that channel). This is done with the boolean settings `_tracksState`, `_isStateSource`, and `_isStateStore`. This is not as complex as it seems, and it does provide great flexibility.

For example, the _browser channel handler_ does manage state: it has a state representation that is made up with a set of attributes (and their values) from all the components in the course. This is totally arbitrary. It is like this just because we wanted to, because it is easy to create/update this representation, and -inversely- it is easy to apply a representation like this to the components in the course. The _browser channel handler_ is also  capable of _saving_ state: it can save this state object to localStorage. It can also load the state from localStarage. So, this default channel handler implements all functionalities related to _state_.

Imagine that we like that state representation, but we do not want to save it to localStorage, we want to save it to an LRS, because we are going to use adapt-tkhub-xAPI, for xAPI tracking. The setup would be quite easy:

- In trackingHub, we should use enable the default browserChannel, and set _tracksState to true (so it updates its internal state representation). We should set _isStateSource and _isStateStore to false.
- In adapt-tkhub-xAPI, we should add a channel and set _tracksState to false, and _isStateSource and _isStateStore to true. All other xAPI configuration settings will depend on you particular setup.

This way, as the user goes through the course, the _browserChannel_ will update the state representation, but the _save_ operation will be performed on the xAPI channel, thus the **full** state, (the `_state` object in trackingHub) will be saved to the LRS. Also, the _load_ operation will be performed on the xAPI channel, so the state information will be loaded from the LRS. 

If we want a custom state representation, with additional data that is not available in the _browser channel_, we could create another Channel Handler that only implements the state representation functions (no save, no load, no launch sequence, no message composing). For example, if we want to measure the time that the learner spends in a page, or the time she/he takes to interact with the components, or whatever. We can implement only that, and then configure channels in such a way that our new representation is used, and the 'basic' state representation provided by the default _browserChannel_ is turned off.

Again, the objective is **not** to go crazy with channels, state representations etc. and having a zillion things going on in one course. Most likely, in a given course/setup, there will only be one or two channels going on, with probably just one backend. But the idea is to allow developers to pick and choose whatever combination of things they need for their particular use case, and/or allow them to easily build a customized solution, knowing where the main functionalities should be.

As a related note, in xAPI saving state to an LRS is described in section 2.3, as "Generally, this is a scratch area for Learning Record Providers that do not have their own internal storage, or need to persist state across devices.". And then, it explains how the LRS should behave. However, this is one of those areas where the LRS vendor might impose some limits: they might not allow clients to store any unbound amount of data. 
Having the flexibility to easily implement a custom backend to store state data can be pretty convenient.


## In the code...

The functions related to state management are clearly delimited in `browserChannelHandler.js`. Every time an event happens (`processEvent`) the `updateState` function is called.This ultimately builds the state representation by calling the  `getUpdatedLocalState` function. What this function does is quite simple: it loops through all the components in the course, and 'saves' a set of pre-defined attributes (and their values) in an object. That is the state representation.

The `saveState` function just stringifies that object and puts it in localStorage. In your custom channel handler, if you wanted to send this information to your own backend, you here you would just make the appropriate ajax calls to your custom endpoints.

The `loadState` function is quite easy to understand too. Notice that it loads the **full** state. Any channel handler that implements loadState should trigger a 'stateLoaded' event, so trackingHub knows when the loaded state is available.

When trackingHub hears the 'stateLoaded' event, it essentially loops through all the _channel handlers_ that are active, and calls the function `applyStateToStructure` on each of them. In this context, **strutcure** refers to the course itself. Since state representations are arbitrary and transparent to trackigHub, each channel handler must know what to do with the state representation that it saved. In the case of `browserChannelHandler.js` it just loops through objects in the representation (which were some attributes and their values, of each component) and restores those attributes on the course. If you are using pageLevelProgress in your course, the progress information should be automaticall reflected.

The adapt-tkhub-xAPI extension implements the state Save and Load functionality, but it does not add any specific internal state representation.
