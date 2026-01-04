### 1) Google Query: jquery to react migration site:www.reddit.com

- https://www.reddit.com/r/react/comments/1ai9hj0/best_resource_to_go_from_jquery_to_react/
    - rebuild in react
- https://www.reddit.com/r/reactjs/comments/11zmtwb/transitioning_from_vanilla_js_and_jquery_to/
- https://www.reddit.com/r/reactjs/comments/q8dd8k/question_about_migrating_from_jquery_to_react/
- https://www.reddit.com/r/react/comments/1idtff5/how_to_use_jquery_libraries_in_a_react_standalone/
    - separate projects
- https://www.reddit.com/r/reactjs/comments/tgdgvc/tips_to_migrate_from_sphaghetti_aspnet_mvc_jquery/
- https://www.reddit.com/r/dotnet/comments/1ac72i9/best_approach_for_migrating_a_large_aspnet/
  - I have never seen any successful migration that choose the path of "part of the site will use React and part of it will use whatever-old-technology", they always create a bigger mess
- https://www.reddit.com/r/dotnet/comments/19f9gwh/advice_on_migrating_large_net_framework_monolith/


### 2) 2022 engineering blog: https://www.druva.com/blog/key-takeaways-migrating-our-webui-from-jquery-to-react

- We brainstormed quite a few ideas about how to plug in React in our existing jQuery code, such as:
    - Keeping two separate apps for jQuery and React.
    - iFrame-based approach — An iFrame (short for inline frame) is an HTML element that allows an external webpage to be embedded in an HTML document. Unlike traditional frames, which were used to create the structure of a webpage, iFrames can be inserted anywhere within a webpage layout. In an iFrame-based approach, the parent page could still be in jQuery, but individual components within the page could be created in the separate react app. For example, an existing user details page that is in jQuery could have child sections like basic user details, charts, etc. These child sections could be built using React and injected as an iFrame in the parent user details page.
    - Keeping a single app for both React and jQuery and rendering corresponding pages based on routes. Routes are the paths to navigate to a page in an application. For example — if you are in /home currently, which can be an existing jQuery page or route, and if you click on a link to navigate to /home/details, it can be a new React page or route.

## Google Query: "webforms migration reddit" - January 4, 2026

### 1) Reddit: Best Approach for Migrating a Large ASP.NET WebForms App to React?

source: https://www.reddit.com/r/dotnet/comments/1ac72i9/best_approach_for_migrating_a_large_aspnet/

BorderlineGambler

- Refactor code to decouple webforms code from the backend
- Pull out into APIs
- Rewrite in react

### 2) Reddit: When migrating out of WebForms, how important is it to refactor the WebForms code first?

source: https://www.reddit.com/r/dotnet/comments/1om01ro/when_migrating_out_of_webforms_how_important_is/

Merry-Lane

- says to avoid refactoring first because that could break something (especially without tests)


### 3) Reddit: Recommended stack for a Legacy Web forms application

source: https://www.reddit.com/r/dotnet/comments/1pzohc7/recommended_stack_for_a_legacy_web_forms/

MrLyttleG

- It took a total of four years with a small team.

### 4) Reddit: Best migration path for .NET Web Forms to something modern? (Outdated skills)

source: https://www.reddit.com/r/dotnet/comments/e9smis/best_migration_path_for_net_web_forms_to/

(not much of note)

### 5) Suggestions for ASP.Net WebForms Migration

source: https://www.reddit.com/r/dotnet/comments/1klru2g/suggestions_for_aspnet_webforms_migration/

(not much of note)

### 6) How to gradually replace Webforms with a SPA

source: https://www.reddit.com/r/dotnet/comments/16zwt11/how_to_gradually_replace_webforms_with_a_spa/

(not much of note?)

## Questions

1) Architecture choices
    - clean architecture
    - vertical slice architecture
    - dependency injection
    - CQRS
2) Can we start with a proof-of-concept with all desired technologies and integrations?
3) Should we start with moving logic out of aspx and aspx.cs into a utility project?
4) How much refactoring to make the code base modular?
    - keep in mind the tradeoff between improved code vs chance of introducing bugs
5) What modules should be pulled out?
6) How can AI be leveraged?
7) How much time per week should we spend on each goal?
8) How can a frontend be incrementally migrated (i.e. MVC to SPA)?

### TO READ

- https://www.jimmybogard.com/tales-from-the-net-migration-trenches/
- https://devblogs.microsoft.com/dotnet/incremental-asp-net-to-asp-net-core-migration/