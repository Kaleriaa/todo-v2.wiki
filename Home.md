# Welcome to the todo-v2 wiki!

## Importing Components
In your React ToDo app, you can import different components for use on different pages. The import is done using **ts path**.
To import a component, first create an `@components` folder in the src directory, and then put your component files inside of the folder.

`
import { Login } from '@components/login'
import { BgAnimated } from '@ui/bg-animated'
`

Here, we import the Login component from login.ts, which is located in the `@components` folder. Similarly, we also import the BgAnimated component from bg-animated.ts, which is located inside an `@ui` folder in the src directory.

## Styled Components
To style your components, use styled-components.

`
import styled from 'styled-components'
const Container = styled.div'
    width: 100%;
    height: 100%;
    display: grid;
    gap: 45px;
    place-content: center;
'
const Title = styled.span'
    font-size: 50px;
    text-align: center;
    color: var(--dark-grey);
'
`
In the above example, we define the styles for the outer container of our Home page, using the styled.div and styled.span methods provided by styled-components.

## Using Components
Now that you've imported and styled your components, you can use them in your page layouts.

`
const Home = () => {
    return (
        <Container>
            <Title>ToDoS</Title>
            <Login />
        </Container>
    )
}
`

In the example above, we use the styled Container & Title components that we made earlier, as well as the imported Login component. This will render these components on the Home page.

## Exporting Pages
Once your main page file (in this case, Home.ts) is complete, you can export it to be imported in your App.ts file.

`
import React from 'react'
import { BrowserRouter as Router, Route, Switch } from "react-router-dom";
import Home from './pages/Home'
const Home = React.lazy(() => import('@pages/home'))
const ToDo = React.lazy(() => import('@pages/todo'))
export const App: React.FC = () => {
    return (
        <React.Suspense>
            <Routes>
                <Route index path="/todo-v2/" element={<Home />} />
                <Route path="/todo-v2/todos" element={<ToDo />} />
            </Routes>
        </React.Suspense>
    )
}
`

Here, we import Home.ts and set it up as a route to be displayed in our main App.ts component using react-router-dom.

## Integration with Firebase
To integrate Firebase into your ToDo app, first import the necessary Firebase libraries:

`
import firebase from "firebase/app";
import 'firebase/firestore';
`

Then, initialize your Firebase app by creating a new file called firebase.js and adding the following code:

`
import firebase from "firebase/app";
import 'firebase/firestore';
const firebaseConfig = {
  // Your Firebase configuration here.
};
firebase.initializeApp(firebaseConfig);
const db = firebase.firestore();
export { db };
`

Once you've initialized Firebase, you can use it throughout your application to add authentication, user data or various CRUD operations on data.