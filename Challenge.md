# Full Stack Challenge

This is where you get to show us what you can do. Write us a Node API and a TypeScript
single page app that fulfils the spec below and meets the criteria listed.

We know tech tests have a habit of taking a whole weekend, but that’s not necessary here.
You should spend a few hours on this (that’s what we’re expecting). Of course if you want to
spend a weekend and build The World’s Greatest Tech Test we’d be thrilled to review it.

We also use this same test for all of our developers - junior, senior, principal etc - and we’ll
be keeping the level of the role in mind when reviewing. So junior devs will get a little more
slack, while principal devs should come prepared to make us wonder if we’re even qualified
to review your work.

## The Spec
So just what is it this app and API should do? Nothing too tricky (machine learning and
bitcoin don’t come into it). It should just meet the following requirements:

1. The app should display an attractive list of delicious cakes (with pictures!)
2. You should be able to click on a cake to view its details and bask in its glory
3. You should be able to add another cake
4. You should be able to delete an existing cake
5. All cake data should come from the API, using standard GET/POST/DELETE HTTP endpoints

**So what is a cake? It has the following fields:**

```
id: <number> (required),
name: <string> (required, no more than 30 characters),
comment: <string> (required, no more than 200 characters),
imageUrl: <string> (required),
yumFactor: <number> (required, number between 1 and 5 inclusive)
```
## The Criteria

* Both API and app should be deployed to the internet and happily talking to each
other
* Both API and app should be downloadable and runnable with a simple git clone ->
npm install -> npm start (yarn is fine too!)
* The app should look professionally made. We’re not expecting you to create your
own Design System but the styling should stand up as a modern website to non
technical users, and be ok at various screen sizes.
* Pick the front end framework relevant to the job you’re applying for. This is most
likely between React and Angular, but if the job description says Svelte....
* Don’t worry about authentication (that made you feel better, right?)
* A lot of modern software development is about using 3rd party packages the right
way, so pick your favourites and show us you know how to use them
* We’re expecting the app to do things you’d expect of a modern website, and your
understanding of what that means is part of the Test! Things like validation and error
handling wouldn’t be a bad place to start though..
* The same goes for the API - make your own choices about data persistence, server
framework etc, and we’ll see if they add up

Good luck!