# How can i add i18n?

By default RyunixJS does not support it, but the [i18n-js](https://www.npmjs.com/package/i18n-js) package works perfectly well with Ryunix.

```jsx
import { useStore } from "@unsetsoft/ryunixjs";
import { I18n } from "i18n-js";

const i18n = new I18n({
  en: {
    hello: "Hi!",
    message: "Edit App.ryx and save!",
  },
  es: {
    hello: "Hola!",
    message: "Edita App.ryx y guarda!",
  },
});

i18n.defaultLocale = "en";

function App() {
  const [lang, setLang] = useStore("en");

  i18n.locale = lang;

  const language = (c) => {
    setLang(c.target.value);
  };

  return (
    <div className="main">
      <h1>{i18n.t("hello")}</h1>
      <select onChange={language}>
        <option value="en">English</option>
        <option value="es">Spanish</option>
      </select>
      <p>{i18n.t("message")}</p>
    </div>
  );
}

export default App;
```

# This uses React?
Although it may seem like it, no. Ryunix does not use React.

# Why I see: React is not defined, if React is not used in this framework?
While not using React, Ryunix uses the react plugins and presets found in babel. This way, Ryunix can render.

# Why don't you create your own babel presets?
Doing so would take a long time, and there is still a lot I don't know about how React works inside. And using babel is very complicated, if you are interested in creating these presets and plugins for Ryunix in babel you are free to create a Fork and send it in a new branch to be added in the future.

# Ryunix supports React? Can I install React and use React together with Ryunix?
Ryunix does not support React, react functions or Hook will not work if you import it into Ryunix.

# Can I modify the webpack.config.js file?
Unfortunately it is not possible. but you can use these webpack enabled commands

- port: `dev: "ryunix server --port 8080"`
- open on browser: `dev: "ryunix server --browser"`