I guess clone the repo and type `node server.js` to start the server, browse the localhost and it's route localhost/contact.

1. What is the difference between res.send() and res.sendFile()? When would you use one over the other?
> res.send() is having the response send back data such as objects, JSON, arrays, numbers, booleans, etc. res.sendFile() is having the response stream content from the file system, like from public directory or root perhaps. You can stream HTML, PDF, or images.

2. Why is the path module necessary when serving files? What could go wrong if you just used a relative path like 'public/index.html'?
> `path` module helps us normalize directory pathing regardless of what path structure a server runs in, for example windows uses backslashes \ while other OS might use forwardslashes / path.join() is a method used to normalize the file structure and return an absolute path that we can use regardless on how it is shaped.

3. How would you add a third page (e.g., a menu page) to this server? What steps would you take?
> make a menu.html and route it to /menu or something to that effect then respond with sending back a streamable file while using the path.join() and construct a normalized pathing from public to menu.html like public/menu.html