# Welcome to the Reactive Builder project page.
## What is Builder?
The builder pattern is a popular object creation software design pattern. You can find more details on the Wikipedia page
https://en.wikipedia.org/wiki/Builder_pattern with code examples and diagrams.

Schema below shows a typical time line for the builder pattern in a single thread app.
<img src=https://github.com/aegisql/conveyor/blob/master/doc/img/builder1.png height=40% width=40% alt="Singl Thread Builder">

It starts with creating an instance of the Builder. Builder can be empty or provide some reasonable default values for its building parts. Building parts show up in certain order defined by developer of the app. As soon as all necessary building parts arrive, actual building process starts. Result of the building process is some Product object. Builder object after that is usually discard.

Classic Builder schema is usually insensitive to order of its building parts. However, decision when exactly call building process is critically important to obtain correct and consistent results. Knowledge about that exact moment is implicitly present in code which is using the Builder and providing building parts to it.

## What is Reactive Builder?

Now imagine that you have to build more than one Product objects (usually, much more than one), and that different building parts arrive asynchronously from independent sources. It means that at every moment you have several instances of the Building waiting for their parts, in different state of incompletion. You know which parts already arrived, but you cannot make any predictions about order and pace of other data coming. You need to make a decision and build the Product as soon as all necessary part became available or discard the build after certain awaiting time. Its quite obvious that each Builder and its Building parts must possess some ID to bind incoming data with proper instance of the Builder.

<img src=https://github.com/aegisql/conveyor/blob/master/doc/img/builder2.png height=100% width=100% alt="Reactive Builder">

