We welcome people to contribute to the portal.

If you would like to contribute to the portal then you should follow the steps below:

- First it might be a good idea to raise an issue for the problem as it may be something that we are already looking at, and we may also be able to give you some pointers.
- If you decide you want to contribute then start by taking a fork from our `dev` branch
- Once you have added your fix or feature then there are a few things that need to be double checked:
  - If your changes are in the node middleware:
    1. Check that any module dependencies have been added to the [dependencies file](https://github.com/pmlrsg/GISportal/blob/master/package.json)
    2. Make use of inbuilt functions such as 'requiresValidUser
    3. Make sure that routes work for portals running in subfolders
  - If your changes might be used in the collaboration features:
    1. You need to make sure that important actions trigger events
    2. Make sure that the event is handled in the [`src/js/collaboration-event-bindings.js`](https://github.com/pmlrsg/GISportal/blob/master/src/js/collaboration-event-bindings.js)
    3. Make sure that the trigger is caught inside the [`src/js/collaboration.js`](https://github.com/pmlrsg/GISportal/blob/master/src/js/collaboration.js) file and the corresponding action happens on the collaborations members side
  - If your changes effect the state of a users session
    1. Make sure that the feature is added to the `saveState` and `loadState` functions inside the [`src/js/gisportal.js`](https://github.com/pmlrsg/GISportal/blob/master/src/js/gisportal.js) file
- All done? Great! Create a merge request back into `dev` and we will try to get your fix/ feature into the repo ASAP