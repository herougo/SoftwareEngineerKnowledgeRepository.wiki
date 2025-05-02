Table of Contents

- [1: Wrappers Around Logic Involving Redux Dispatch](https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/Code-Review-React-Code-Snippets#1-wrappers-around-logic-involving-redux-dispatch)
- [2: Extract Prop Data into a Hook](https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/Code-Review-React-Code-Snippets#2-extract-prop-data-into-a-hook)
- [3: Separate Components into Display Components and Containers](https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/Code-Review-React-Code-Snippets#3-separate-components-into-display-components-and-containers)

### 1: Wrappers Around Logic Involving Redux Dispatch

Recommendation: extract reusable flows into their own hooks

```Javascript
import { useDispatch } from 'react-redux';
import { useNavigate } from 'react-router-dom';
import { logout } from './userSlice';
import { axiosLogout } from './userService';
import { useCallback } from 'react';

const useLogoutFlow = () => {
  const dispatch = useDispatch();
  const navigate = useNavigate();

  const logoutHandler = useCallback(async () => {
    try {
      await axiosLogout();
      dispatch(logout());
      navigate('/');
    } catch (error) {
      console.error('Logout failed:', error);
      // Optional: show a notification or retry
    }
  }, [dispatch, navigate]);

  return logoutHandler;
};
```

Why list dispatch and navigate as dependencies?

- dispatch: not really needed, but good for lint
    - source: https://stackoverflow.com/questions/56795607/what-are-the-cases-where-redux-dispatch-could-change
- navigation: The useNavigate() hook depends on useLocation().pathname + (a few other things).
    - source: https://stackoverflow.com/questions/73721043/react-router-usenavigate-with-a-useeffect-hook-proper-way-to-use

### 2: Extract Prop Data into a Hook

Problem: you have a Tab Control and a TabAContent component and you want the state of the TabAContent to persist while on another tab.

- Solution: Extract the whole state (and possibly functions too) into a hook. The name of the hook would be, for example, "use____PropData", where ____ is replaced with the component name.

Folder structure:

- HomePageContent.js
- tabs
    - TabAContent
        - index.js
        - hooks.js: contains useTabAContentPropData
        - TabAContent.js
        - (types.ts for typescript)
    - TabBContent
        - ...

```JavaScript
// HomePageContent.js

import { Tabs, TabsContent, TabsList, TabsTrigger } from "@/components/ui/tabs"; // shadcn
import { TabAContent, useTabAContentPropData } from './tabs/TabAContent';
import { TabBContent, useTabBContentPropData } from './tabs/TabBContent';
import { useState } from 'react';

const HomePageContent = () => {
    const [tab, setTab] = useState("A");
    const tabAContentPropData = useTabAContentPropData();

    const onTabValueChange = (value) => {
        setTab(value);
    };

    return (
        <div className='home-content'>
            <Tabs 
                value={tab}
                onValueChange={onTabValueChange}
            >
                <TabsList className=''>
                    <TabsTrigger value="A"> A </TabsTrigger>
                    <TabsTrigger value="B"> B </TabsTrigger>
                </TabsList>
                <TabsContent value="A">
                    <TabAContent propData={tabAContentPropData} />
                </TabsContent>
                <TabsContent value="A">
                    <TabBContent />
                </TabsContent>
            </Tabs>
        </div>
    );
}
```

### 3: Separate Components into Display Components and Containers

From reading [this article](https://dev.to/serifcolakel/best-practices-for-writing-clean-react-code-with-examples-4b90), I came across the good idea to separate a proposed component into the following components.

1) **Display Component**: a "dumb" component, which simply renders the UI based on the props. It can receive, for example, an onClick function as a prop.
2) **Container**: Contains the Display Component, as well as hook usage, state, etc which gets passed as props to the display component.

Advantages

- makes components more testable
- separation of concerns

Example Code

```JavaScript
const HomePageContainer = () => {
  const { data, error, status } = useFetch('https://api.example.com/data');

  return <HomePage apiData={{ data, error, status }}></HomePage>
};

const HomePage = ({apiData}) => {
  const { data, error, status } = apiData;

  if (status === 'idle' || status === 'loading') {
    return <div>Loading...</div>;
  }

  if (status === 'error') {
    return <div>{error}</div>;
  }

  if (status === 'success') {
    return <div>{data}</div>;
  }
};
```

To add to Web Dev Simplified's folder structure, searate a component file into a folder with the following files.

1) ComponentA.ts
2) ComponentAContainer.ts
3) ComponentA.css
4) hooks.ts (if necessary)
5) index.ts
6) types.ts