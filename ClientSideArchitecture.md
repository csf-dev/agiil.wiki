The client-side architecture is still mainly up for grabs, as no client-side code has been written.

## Decisions made
I have installed **WebPack** (from Node/npm) in order to make a number of technologies available, such as SASS compilation.

I am also expecting to perform some kind of *transpiling* or similar, currently planned to be **BabelJS** for transpiling the latest ECMSScript into ES5 (supported by all of my target browsers).

## Decisions not made
I am currently planning on using **ReactJS** alongside **Redux** for MVVM.

I have taken a look at **KnockoutJS** and nearly selected this, but it is now too old a framework, with a rather uncertain-looking future.

I have also evaluated **Angular** but IMO this is too large and too opinionated.  *Once I begin down the Angular path, forever will it dominate my destiny* (hehe).