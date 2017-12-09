# The Views
There are three main views in this app.
These views are initiated in the root component `<App>` and passed down through the tree, informing the children and directing rendering.

- ### Home       
     *initial*
    - **From Views**: Portfolio, Feature, `onload`    
    - **To Views**: Portfolio
- ### Portfolio 
    - **From Views**: Home, Feature    
    - **To Views**: Feature, Home
- ### Feature 
    - **From Views**: Portfolio    
    - **To Views**: Portfolio