`yarn add @unsetsoft/ryunix-navigation`


```jsx
import { Router } from "@unsetsoft/ryunix-navigation";
import { Link } from "@unsetsoft/ryunix-navigation";

function Next() {
  return (
    <div>
      <Link to={"/prev"} className="button">
        Next
      </Link>
    </div>
  );
}

function Prev() {
  return (
    <div>
      <Link to={"/"} className="button">
        Prev
      </Link>
    </div>
  );
}

function App() {
  return (
    <div className="main">
      <Router path="/" component={Next} />
      <Router path="/prev" component={Prev} />
    </div>
  );
}

export default App;
```











