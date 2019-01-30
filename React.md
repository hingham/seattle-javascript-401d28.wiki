#### Deployment Stuff on AWSS
##### requirements / what we need to do

* Git push triggering: Start a build whenever we push new commits to our repository.
* npm build: We need a node environment that can run the create-react-app build script to generate the js, html, and css files for our application.
* S3: We need a place to actually store and host the files. For AWS we will use the Simple Store Service (S3).
* A CDN: Though it is possible to serve files directly from S3, a much more performant solution will be to serve the files from a Content Delivery Network, which in our case will be CloudFront.


Class Notes: Making Tests for React
```javascript

```
#### Add dependencies to package.json
enzyme exzyme-adapter-react-16


```javascript
import React from ('react');
class App extends React.Component {
 export default props => {
    return {
      //same thing as <React.Fragment>
      <> 
      <thing/>
      </>
    }
  }
}

##### thing.js

```javascript
import React from ('react');

class Thing extends React.Component{
  constructor(props){
    this.state = {stuff: true}
  }

  handleClick = (e) =>{
    //onClick --does the state change?
    this.setState({stuff: !this.state.stuff});
  }

  render(){
    return {
      <section className="thing">
        <span> Stuff: {this.state.stuff.toString()} </span>
        <button onClick={this.handleClick}>Change Stuff</button>
      </section>
    }
  }
}
```

##### Setup file setupTests.js to be imported at the top of all test files
```javascript
import Enzyme, {shallow, render, mount} from 'enzyme';
import Adapter from 'enzyme-adapter-react-16;

Enzyme.configure({adapter: new Adapter()})'

global.shallow = shallow,
global.render = render,
global.mount = mount,
global.rootDirectory = __dirname;
```

tests go in src => __tests__ => src => components =>thing.test.js (good to make the test folder match)
```javascript
import React from 'react';

import renderer from 'react-test-renderer';
import Thing from '../../../components/thing';

describe('<Thing />', () =>{
  it('is alive'), () =>{
  let component = shallow(<Thing/>);
  expect(component.find('span').exist()).toBeTruthy();
 }

  it('changes state on a click', () +>{
  let component = mount(<Thing />);
  let button = component.find('button');
  button.simulate('click');
  expect(component.state('stuff')).toBe(false);
  expect(component.find('span')).text.toContain('false');
})

})
```

##### Snapshot test
* react will get the markup and throw it in a file, then compares against it

```javascript
  it('renders correctly', ()=>{
  const tree = renderer.create(<Thing/>).toJSON();
  expect(tree).toMatchSnapshot();

  })
```

