# createContext
```jsx
import { useStore } from "@unsetsoft/ryunixjs";
import Context from "./Context/testContext";
import Test from "./test.ryx";
function App() {
  const [message, setMessage] = useStore();

  Context.Provider({
    message,
    setMessage,
  });

  return (
    <div>
      <Test />
    </div>
  );
}

export default App;
```