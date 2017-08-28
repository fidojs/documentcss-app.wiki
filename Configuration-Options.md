## New Project

If you want to generate a new project, then choose a directory that doesn't exist:

<img src="https://user-images.githubusercontent.com/990216/29770993-3ed6fcf8-8bb7-11e7-9bbc-01428cb846ba.png" width="50%">

For the next dialog, click "Cancel" to opt into using `bit-docs.dest`:

<img src="https://user-images.githubusercontent.com/990216/29795347-75109522-8c11-11e7-990c-34c73947dea7.png" width="50%">

`documentCSS.app` will pull the value of `dest` dynamically, so if you edit `package.json` to change the value of `dest`, that will be detected.

For the final dialog, leave the default value "generate" for the `npm run <command>`:

<img src="https://user-images.githubusercontent.com/990216/29795420-bfff92fe-8c11-11e7-8f93-f43e3f6fc144.png" width="50%">

## Existing Project: CanJS

First, `git clone` the CanJS repository to your `~/Desktop`:

<img src="https://user-images.githubusercontent.com/990216/29795502-24d144fc-8c12-11e7-995e-0752d4164178.png" width="75%">

Then point the first dialog of the `documentCSS.app` there:

<img src="https://user-images.githubusercontent.com/990216/29795226-eee26250-8c10-11e7-843d-f15094efd587.png" width="50%">

For the next dialog, clear the input field so it is blank and hit OK:

<img src="https://user-images.githubusercontent.com/990216/29795574-6e6f1274-8c12-11e7-9db7-f6288a15574b.png" width="50%">

This is necessary because the CanJS repo puts it's `index.html` in the root directory.

For the final dialog, enter "document" for the `npm run <command>`:

<img src="https://user-images.githubusercontent.com/990216/29795653-bbd854a8-8c12-11e7-9911-ec61cfe5f62d.png" width="50%">

The "document" command is what's configured in the CanJS repo [as seen in the `package.json`](https://github.com/canjs/canjs/blob/049a5fee91585570705604e5e8a74ec31bb8e6ad/package.json#L22).