The client-side architecture is still mainly up for grabs, as no client-side code has been written.

## Decisions made
I have installed **WebPack** (from Node/npm) in order to make a number of technologies available, such as SASS compilation.

I am also expecting to perform some kind of *transpiling* or similar, currently planned to be **BabelJS** for transpiling the latest ECMSScript into ES5 (supported by all of my target browsers).

## Decisions not made
I am currently planning on using **KnockoutJS** for MVVM, and choosing to eschew Angular, as it is a huge framework with massive buy-in.  However, this decision is not yet concrete.