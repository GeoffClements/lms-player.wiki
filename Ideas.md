## Get `SlimBuffer` to run in its own thread - *Done*

This way, the buffer can periodically fill itself. This will prevent the "long reach-back" to the LMS server directly from the audio thread.


## Remove `SlimBuffer` dependency on `Arc<Mutex<StatusData>>`

Currently the user is forced to have a `Arc<Mutex<StatusData>>` type to create a `SlimBuffer`. Maybe a callback to a user-defined function wrapped in an `Option` would be better. Users of `lms-proto` can implement their own update of `StatusData` in this callback.
