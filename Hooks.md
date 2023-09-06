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