Table of Contents

- [1: Wrappers Around Logic Involving Redux Dispatch](https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/Code-Review-React-Code-Snippets#1-wrappers-around-logic-involving-redux-dispatch)
- [2: Extract Prop Data into a Hook](https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/Code-Review-React-Code-Snippets#2-extract-prop-data-into-a-hook)
- [3: Separate Components into Display Components and Containers](https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/Code-Review-React-Code-Snippets#3-separate-components-into-display-components-and-containers)
- [4: Making Tailwind More Modular](https://github.com/herougo/SoftwareEngineerKnowledgeRepository/wiki/Code-Review-React-Code-Snippets#4-making-tailwind-more-modular)

### 1: Wrappers Around Logic Involving Redux Dispatch

Recommendation: extract reusable flows into their own hooks

```Javascript
import { useDispatch } from 'react-redux';
import { useNavigate } from 'react-router-dom';
import { logout } from './userSlice';
import { axiosLogout } from './userService';
import { useCallback } from 'react';

const useLogoutFlow = (afterLogoutCallback) => {
  const dispatch = useDispatch();
  const navigate = useNavigate();

  const logoutHandler = useCallback(async () => {
    try {
      await axiosLogout();
      dispatch(logout());
      navigate('/');
      afterLogoutCallback();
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

Alternatively, you can group the container (named ComponentAContainer) and display (named ComponentADisplay) components in one ComponentA.ts file, and give ComponentAContainer an alternate name of ComponentA. That way, outside users of the component only know about the full component (without knowing it has been split up), but the display component can still be tested.

### 4: Making Tailwind More Modular

Problem: Using Tailwind naively can lead to Components cluttered with many classes.

Proposed Solution:

- Use a withStyle HOC, which separates the generic styling from the styling specific to that component.
- Store tailwind classes in objects (mapping categories to tailwind classes), then aggregate and convert to string when desired.

```TypeScript
import { DetailedHTMLProps, ButtonHTMLAttributes } from 'react';

export type ButtonProps = DetailedHTMLProps<
    ButtonHTMLAttributes<HTMLButtonElement>,
    HTMLButtonElement
>;

const IntrinsicButton = (props: ButtonProps) => {
    return (
        <button {...props} />
    );
}

export type WithStylePropsBase = React.JSX.IntrinsicAttributes & {
    className?: string
};

const concatClassNames = (
    classNames1: string | undefined,
    classNames2: string | undefined
): string | undefined => {
    if (!classNames1) {
        return classNames2;
    } else if (!classNames2) {
        return classNames1;
    } else {
        return `${classNames1} ${classNames2}`;
    }
};

const withStyle = <P extends WithStylePropsBase>(
    WrappedComponent: React.ComponentType<P>,
    extraClassName: string
) => {
    return (props: P) => {
        const newProps = {
            ...props,
            className: concatClassNames(props.className, extraClassName)
        };
        
        return (
            <WrappedComponent {...newProps} />
        );
    };
};

const tailwindClasses = {
    'colour': 'bg-blue-500 text-white hover:bg-blue-300 active:bg-blue-500',
    'border': 'border-0 rounded-full',
    'other': 'text-base whitespace-nowrap cursor-pointer'
};

const BlueButton = withStyle(
    IntrinsicButton,
    Object.values(tailwindClasses).join(' ')
);
```

Advantages

- tailwind classes are grouped by function using an object
    - the tailwind compiler should still recognize these classes (even when inside an object)
- shorter BlueButton code (makes use of Higher-Order Components)

Further Improvement

- current implementation cannot handle dynamic tailwind class use (e.g. replacing `left-nav__btn left-nav__btn--active`.

Comments

- Requires the creation of IntrinsicButton, since `button` is not a component.

Possible Recommendations

- Use withStyle around once for a particular component.
    - (no withStyle) component-specific classes should go in the display component itself
    - (withStyle) generic class should be added with withStyle
- You can name the keys in the tailwind class object based on aggregate behaviour of the classes (e.g. `for_two_children_with_maximal_gap`).
- When grouping tailwind classes into objects, avoid creating a hierarchy of objects in an attempt to avoid repeating code. They're just classes. You shouldn't need to track down multiple files to get the full context. Instead, you can probably just add simple test suite which checks implied hierarchies programmatically.

```JavaScript
// BAD (probably)
const picTailwindClasses = {
    'flex': 'flex justify-center items-center',
    'other': 'overflow-hidden'
};

// (flatten the object before using)
const circularPicTailwindClasses = {
    'pic': picTailwindClasses,
    'shape': 'aspect-square rounded-full'
};

// BETTER?
const circularPicTailwindClasses2 = {
    'reuse': {
        'pic': {
            'flex': 'flex justify-center items-center',
            'other': 'overflow-hidden'
        },
    },
    'shape': 'aspect-square rounded-full'
};
```

Questions

- Is there anything wrong with this that I can't think of?

Updates

- October 25, 2025: this looks a lot like class variance authority