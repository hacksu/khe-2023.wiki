
# [/projects/](https://github.com/hacksu/khe-2023/tree/main/projects)

This project is structured as a monorepo, which means that it contains multiple projects (independently executable codebases) in one repository. Reductively: The **server** project is responsible for storing data and responding to low-level requests to view or change it; the **staff** project consists of web pages that will allow staff to access and modify that the data that they need; and the **web** project consists of pieces of web pages that can be used to display information to or receive information from users of the public-facing Kent Hack Enough website.





<details open><summary>Subfolders of /projects/</summary>



## [/projects/server/](https://github.com/hacksu/khe-2023/tree/main/projects/server)


<img src="images/projectsserver-89348841.svg" width="500" height="auto">


This project is a Node.js server program written in TypeScript that uses Express to manage user sessions, execute middleware (helper functions triggered for each incoming request), and provide a couple of simple routes. It defines procedures for handling communication with clients with the tRPC library. It defines schemas for the objects that will be passed back and forth between the client and the server with the zod library. It defines schemas for the objects that will be persistently stored in MongoDB with the mongoose library.

Note: while the project is in development, this program also creates a reverse proxy that makes pages from the other projects available at `localhost:5000` and `staff.localhost:5000`. During production, the same thing will be done by a faster program called nginx.


## [/projects/staff/](https://github.com/hacksu/khe-2023/tree/main/projects/staff)


<img src="images/projectsstaff-df8b27d8.svg" width="500" height="auto">


This is a website built with Next.js, which is a library that automatically turns React components into web pages. React components are reusable user interface elements. They are defined by functions that return HTML elements and/or other React components and automatically update themselves based on the variables within their internal state; React components can also be classes, but we are not planning on using those. We are using a bunch of existing React components defined by the library Mantine whenever possible to avoid having to write them ourselves. This website communicates with the server project by invoking the tRPC procedures it defines.

Next.js uses file system-based routing, which means that it automatically turns the components in the "pages" directory into... pages; except for the files \_app.tsx and \_document.tsx, which are special containers that go around the other pages. The rest of the directory structure is customizable.


## [/projects/web/](https://github.com/hacksu/khe-2023/tree/main/projects/web)

The web project is architected almost exactly like "staff", except that since its purpose is to deliver reusable React components, focus less on the "pages" directory.




<hr>

</details>





Dependencies are installed and managed by the program **npm**, which is also the name of [the website that distributes them](https://www.npmjs.com/). Each project within the monorepo is defined as an npm workspace, meaning that npm (the package manager) knows that each is a separate thing, and you can run commands in specific workspaces with the `-w projects/[project name]` flag. Turborepo, an application used to efficiently build monorepo code, also knows about workspaces, and you can pass their names to its `--filter` argument to get it to run commands for only specific workspaces. The repository readme gives some practical examples of this stuff too.

## Videos explaining many of the major dependencies:

1. [Node.js](https://www.youtube.com/watch?v=ENrzD9HAZK4)
2. [TypeScript in 100 Seconds](https://www.youtube.com/watch?v=zQnBQ4tB3ZA)
3. [TypeScript - Continued](https://www.youtube.com/watch?v=ahCwqrYpIuM&)
4. [React in 100 Seconds](https://www.youtube.com/watch?v=Tn6-PIqc4UM&ab_channel=Fireship)
5. [React Hooks](https://www.youtube.com/watch?v=TNhaISOUy6Q&ab_channel=Fireship)
6. [React & TypeScript](https://www.youtube.com/watch?v=ydkQlJhodio)
7. [React AntiPaterns](https://www.youtube.com/watch?v=b0IZo2Aho9Y&ab_channel=Fireship)
8. [Next.js](https://www.youtube.com/watch?v=Sklc_fQBmcs&)
9. [MongoDB](https://www.youtube.com/watch?v=-bt_y4Loofg)
10. [Monorepos](https://www.youtube.com/watch?v=9iU_IE6vnJ8)

