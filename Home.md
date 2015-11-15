# Welcome to the Reactive Builder project page.
## What is Builder?
The builder pattern is a popular object creation software design pattern. You can find more details on the Wikipedia page
https://en.wikipedia.org/wiki/Builder_pattern with code examples and diagrams.

Schema below shows a typical time line for the builder pattern in a single thread app.
<img src=https://cvws.icloud-content.com/B/ARsawB7di-f8dwy8Jc1fBnuXDETSAdyhYRgD0v9i8ofrL-v2gncFBOv7/builder1.png?o=ArsJ9sRvniKmOg44FFIfS7-sE5zJ6IeowUPjm1aRd-Lg&v=1&x=3&a=Be-VNNBN0rBMA-McLw&e=1447559193&k=KPfOq22uD6Mg0IbrkiWN5w&fl=&r=b3fea440-b616-50e6-6e23-0945ac4c4ad3-1&ckc=com.apple.clouddocs&ckz=com.apple.CloudDocs&z=https%3A%2F%2Fp05-content.icloud.com&s=uI7u2p66QT218Npg2ria9aZGvJM&cd=i height=100% width=100%>

It starts with creating an instance of the Builder. Builder can be empty or provide some reasonable default values for its building parts. Building parts show up in certain order defined by developer of the app. As soon as all necessary building parts arrive, actual building process starts. Result of the building process is some Product object. Builder object after that is usually discard.

Classic Builder schema is usually insensitive to order of its building parts. However, decision when exactly call building process is critically important to obtain correct and consistent results. Knowledge about that exact moment is implicitly present in code which is using the Builder and providing building parts to it.

## What is Reactive Builder?

Now imagine that different building parts arrive asynchronously from independent sources. You do not know which parts already arrived and which are not. You need to make a decision and build the Product as soon as all necessary part became available or discard the build.

<img src=https://github.com/aegisql/conveyor/blob/master/doc/img/builder2.png height=40% width=40% alt="Reactive Builder">