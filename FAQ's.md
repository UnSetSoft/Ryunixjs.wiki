### This uses React?
Although it may seem like it, no. Ryunix does not use React.

### Why I see: React is not defined, if React is not used in this framework?
While not using React, Ryunix uses the react plugins and presets found in babel. This way, Ryunix can render.

### Why don't you create your own babel presets?
Doing so would take a long time, and there is still a lot I don't know about how React works inside. And using babel is very complicated, if you are interested in creating these presets and plugins for Ryunix in babel you are free to create a Fork and send it in a new branch to be added in the future.

### Ryunix supports React? Can I install React and use React together with Ryunix?
Ryunix does not support React, react functions or Hook will not work if you import it into Ryunix.

### Can I modify the webpack.config.js file?
Unfortunately it is not possible. but you can use these webpack enabled commands

- port: `dev: "ryunix server --port 8080"`
- open on browser: `dev: "ryunix server --browser"`