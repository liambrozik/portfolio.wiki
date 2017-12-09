## The Views
There are three main views in this app.
These views are initiated in the root component `<App>` and passed down through the tree, informing the children and directing rendering.

- ### HOME       
     *initial*
    - **Description**: The welcome page that appears on load. It has basic information about myself and allows users to pick which portfolio they want to see.
    - **From Views**: PORTFOLIO, FEATURE 
    - **To Views**: PORTFOLIO
- ### PORTFOLIO 
    - **Description**: Contains all related items that are featured in the particular portfolio.
    - **From Views**: HOME, FEATURE    
    - **To Views**: FEATURE, HOME
- ### FEATURE 
    - **Description**: Contains all related information to the particular item in a portfolio. Basically users will click an item in the portfolio and the FEATURE view is an expansion of that item.
    - **From Views**: PORTFOLIO    
    - **To Views**: PORTFOLIO