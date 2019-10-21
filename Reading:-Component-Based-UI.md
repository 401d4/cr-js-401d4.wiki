## 
### JSX is a syntax extension for JavaScript.
* Used with React because it makes designing the UI easy as opposed to using DOM methods from vanilla JS

#### JSX var expression
`const element = <h1>Hello, world!</h1>;`

#### JSX embedded expression
    `const name = 'Josh Perez';
    const element = <h1>Hello, {name}</h1>;

    ReactDOM.render(
      element,
      document.getElementById('root')
    );`

* Using JSX we are able to create the smallest building blocks of React apps: Elements

* Elements are not to be confused with components, components are MADE OF elements 

* A React Element is what gets returned from components

* They are placed in the component render function

### Funky and Classy Components

#### Funky component example
    `function Welcome(props) {
      return <h1>Hello, {props.name}</h1>;
    }`

* Accepts ONE PROP 
* Nothing different from a normal JavaScript Function


#### Classy component example
    `class Welcome extends React.Component {
      render() {
        return <h1>Hello, {this.props.name}</h1>;
      }
    }`

* Classy components are more involved and will come up in later readings