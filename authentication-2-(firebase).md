## rough steps

installation

* covered for FE/dev

configuration

* covered for FE/dev

code updates

* added test link to signup

* 0-(TODO) figure out how to use the response for email signup

* 0-(TODO) transfer over logic for login

* 0-(TODO) also figure in the logic for auth context (? is it still needed or is the call made to firebase auth from the other logged in views)

   * a bunch of cleanup needed to refactor auth context (affecting most other components); need to look into the observable behavior to check what I actually need to save to context

   * looks like a user guid is being tracked

* 0-(TODO) refactor do not think the Authenticated/Unauthenticated components are necessary, think for each view will be checking the auth status against firebase so all the routes should be defined at a root component

test

remove old auth0 code + configuration

retest

deploy

## temp place the firebase auth logic (FE) into App.js then figure out how to refactor it

probably the nesting of context above Home is not that great

------

## resc

https://github.com/firebase/firebaseui-web/issues/877

------

### 092321 > pm2

* X-(done)remove or refactor sessionToken (get it from fb, not from context)

* X-(done) fix userEmail ref (get from fb, not context)

* X-(done) fix signup (what should happen on BE)

   * handle what happens if the user exists on BE (via email)

* X-(done) fix login


* 0-fix getUserGuid

   * need to rethink, should it require a sessionToken from the FE to BE (like the other api calls)

   * fixed the bad setters


* 0-fix logout (do a review of whole auth context)

* 0-update logic for setting userGuid (signup and logic)

* 0-remove auth0 logic

-----

### 100321

need to combine (on BE routes)

https://firebase.google.com/docs/admin/setup?authuser=0

https://github.com/expressjs/express/blob/master/examples/auth/index.js

https://firebase.google.com/docs/auth/admin/verify-id-tokens?authuser=0

------

### 100521

follow up items

* X-fix logout (do a review of whole auth context)

* X-fix getUserGuid

   * need to rethink, should it require a sessionToken from the FE to BE (like the other api calls)

   * fixed the bad setters

* X-update logic for setting userGuid (signup and logic)

* follow up from 100321 (need to update the auth flow that needs to happen to access the BE API)

* 0-remove auth0 logic

* follow up testing (make sure nothing broke after removing auth0)

------

### 100721

4p > 0-need to refactor event and job apis (wrap logic with the fb admin auth idToken check)


X-(fixed) 3 items

```
index.js:1 error TypeError: Failed to execute 'fetch' on 'Window': Request with GET/HEAD method cannot have body.
    at Events.js:127
console.<computed> @ index.js:1
(anonymous) @ Events.js:143
Promise.catch (async)
(anonymous) @ Events.js:143
Promise.then (async)
callSecureApi @ Events.js:112
(anonymous) @ Events.js:192
Promise.then (async)
(anonymous) @ Events.js:190
Promise.then (async)
(anonymous) @ Events.js:188
invokePassiveEffectCreate @ react-dom.development.js:23487
callCallback @ react-dom.development.js:3945
invokeGuardedCallbackDev @ react-dom.development.js:3994
invokeGuardedCallback @ react-dom.development.js:4056
flushPassiveEffectsImpl @ react-dom.development.js:23574
unstable_runWithPriority @ scheduler.development.js:646
runWithPriority$1 @ react-dom.development.js:11276
flushPassiveEffects @ react-dom.development.js:23447
(anonymous) @ react-dom.development.js:23324
workLoop @ scheduler.development.js:590
flushWork @ scheduler.development.js:545
performWorkUntilDeadline @ scheduler.development.js:157
index.js:1 error TypeError: Failed to execute 'fetch' on 'Window': Request with GET/HEAD method cannot have body.
    at getJobsForUser (jobs-context.js:14)
    at Events.js:149
console.<computed> @ index.js:1
(anonymous) @ jobs-context.js:26
Promise.catch (async)
getJobsForUser @ jobs-context.js:24
(anonymous) @ Events.js:149
Promise.then (async)
callSecureApi @ Events.js:112
(anonymous) @ Events.js:192
Promise.then (async)
(anonymous) @ Events.js:190
Promise.then (async)
(anonymous) @ Events.js:188
invokePassiveEffectCreate @ react-dom.development.js:23487
callCallback @ react-dom.development.js:3945
invokeGuardedCallbackDev @ react-dom.development.js:3994
invokeGuardedCallback @ react-dom.development.js:4056
flushPassiveEffectsImpl @ react-dom.development.js:23574
unstable_runWithPriority @ scheduler.development.js:646
runWithPriority$1 @ react-dom.development.js:11276
flushPassiveEffects @ react-dom.development.js:23447
(anonymous) @ react-dom.development.js:23324
workLoop @ scheduler.development.js:590
flushWork @ scheduler.development.js:545
performWorkUntilDeadline @ scheduler.development.js:157
index.js:1 error TypeError: Failed to execute 'fetch' on 'Window': Request with GET/HEAD method cannot have body.
    at getCompanies (company-context.js:14)
    at Events.js:152


Uncaught TypeError: Cannot read properties of undefined (reading 'name')

```

X-(fixed) another 

```
Request URL: http://localhost:3000/api/company/all/<uguid>
getting 500 error back something is wrong with idToken that gets passed
```

**stuck 2p**

X-(fixed) getCompanies() call keeps returning 500 err but seems like the body is getting passed as expected

Error: First argument to verifyIdToken() must be a Firebase ID token string.

try moving the fetch over to the Events component (then need other helpers to update the company Dict in the context file)

------

#### resc

https://stackoverflow.com/questions/57763991/initializeapp-when-adding-firebase-to-app-and-to-server