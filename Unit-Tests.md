## Info

**Unit tests** - are type of test for individual units or components of the app.
A unit might be an individual function, method, precodure, module or object.

**Jest** - is a JavaScript Testing Framework with a focus on simplicity.

**React Testing Library** - is a very light-weight solution for testing React components

***

## Unit tests workflow

* Create in the same folder of your component file **component_name.test.ts**
* Import necessary utilities
* Use **it** method that take two arguments
  * string with short explanation of what objective of your test, for example ('component renders with or without a name')
  * callback func (usually arrow func) where in the body you write what you **expected** of your tests

***

## Examples

Simple react component:

![Simple react component](https://i.imgur.com/lH5Rzcz.png)

Necessary imports and using **beforeEach** and **afterEach** blocks for isolate the effects of a test to itself

![Preparation part](https://i.imgur.com/A6lWri1.png)

**IT** method:

![test itself](https://i.imgur.com/Nor9qDy.png)

***

## React Testing Library elements & functions

  * The **render** function returns the following objects and helper functions:
    - container
    - unmount
    - getByLabelText
    - getByPlaceholderText
    - getByText
    - getByAltText
    - getByTestId

  * **Search variants**

|  getBy:                   | queryby:                |  findBy:                  |
| ------------------------- |-------------------------| --------------------------|
|   getByText               | queryByText             |    findByText             | 
|   getByRole               | queryByRole             |    findByRole             | 
|   getByLabelText          | queryByLabelText        |    findByLabelText        |
|   getByPlaceholderText    | queryByPlaceholderText  |    findByPlaceholderText  | 
|   getByAltText            | queryByAltText          |    findByAltText          |
|   getByDisplayValue       | queryByDisplayValue     |    findByDisplayValue     |
|   getAllBy                | queryAllBy              |    findAllBy              |

  * **Assertive Functions:**

|                     |                   |                         |
|---------------------|-------------------|-------------------------|
| toBeDisabled        | toBeEnabled       | 	toBeEmpty	    |
| toBeEmptyDOMElement |	toBeInTheDocument | 	toBeInvalid	    |
| toBeRequired        | toBeValid         | 	toBeVisible	    | 
| toContainElement    | toContainHTML     | 	toHaveAttribute	    | 
| toHaveClass         | toHaveFocus       | 	toHaveFormValues    |
| toHaveStyle         | toHaveTextContent | 	toHaveValue	    | 
| toHaveDisplayValue  | toBeChecked       | 	toBePartiallyChecked|
| toHaveDescription				

  Example:

![RTL example](https://miro.medium.com/max/552/1*xCGBRzPvbrtdyIoj9Nasuw.png)

  * **Events:**

   **_fireEvent_** function simulate interactions of an end user 

  Example:
```
describe("App", () => {
  test("renders App component", async () => {
    render(<App />);
    await screen.findByText(/Logged in as/i);
    expect(screen.queryByText(/Searches for React/)).toBeNull();
    fireEvent.change(screen.getByRole("textbox"), {
      target: { value: "React" },
    });
    expect(screen.queryByText(/Searches for React/)).toBeInTheDocument();
  });
});
 ```

  **_userEvent_** API mimics the actual browser behaviour more closely than the fireEvent API. For example, a fireEvent.change() triggers only a change event whereas userEvent.type triggers a change event, but also keyDown, keyPress, and keyUp events.

Example: 

```
describe("App", () => {
  test("renders App component", async () => {
    render(<App />);
    await screen.findByText(/Logged in as/);
    expect(screen.queryByText(/Searches for React/)).toBeNull();
    userEvent.type(screen.getByRole("textbox"), "React");
    expect(screen.getByText(/Searches for React/)).toBeInTheDocument();
  });
});
```

  * **Asynchronous requests:**

official documentation recommend using Mock Service Worker library to declaratively mock API communication in your tests.

Example is [here](https://testing-library.com/docs/react-testing-library/example-intro/#mock)

***

## Useful links
* [Other test examples](https://reactjs.org/docs/testing-recipes.html)
* [Jest docs](https://jestjs.io/docs/en/getting-started)