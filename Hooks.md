### useContext

```jsx
import { useContext } from "@unsetsoft/ryunixjs";
import Context from "./Context"
const Next = () => {
  const { message, setMessage } = useContext(Context);

  const messageHandle = () => setMessage("Hello world");
  return (
    <div>
      {message} <button onClick={messageHandle}>Set Message</button>
    </div>
  );
};
export default Next;
```

### useEffect

```jsx
import { useEffect } from "@unsetsoft/ryunixjs";
function App() {
  useEffect(() => {
    //... Effect
  }, []);
  return (
    <div>
      <p>Hello World</p>
    </div>
  );
}

export default App;
```

### useStore

```jsx
import { useStore } from "@unsetsoft/ryunixjs";

function App() {
  const [count, setCount] = useStore(0);

  const handleButtonClick = () => {
    setCount((c) => c + 1);
  };

  return (
    <div>
      <p>Clicks {count}!</p>
      <button onClick={handleButtonClick}>
        Click to increment
      </button>
    </div>
  );
}

export default App;
```