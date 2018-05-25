After Creation of the Library it Will Create Projects folder within that there is src and with in  that there is lib folder

right Click on the **lib** folder and select **Open in command prompt**

Now We Create a Module in the lib folder using `ng generate module ModuleName`(data-grid) in command prompt

After executing it will appear as shown below


projects
 * tss-grid
    * src
      * lib
         * data-grid
           * data-grid.module.ts
           * data-grid.module.spec.ts
right Click on the **data-grid**(ModuleName) folder and select **Open in command prompt**

Now with in that module create the Component using `ng g c ComponentName`(data-table)  in command prompt


After executing it will appear as shown below

projects
 * tss-grid
    * src
      * lib
         * data-grid
           * data-table
               * data-table.component.ts
               * data-table.component.html
               * data-table.component.css
               * data-table.component.spec.ts 
           * data-grid.module.ts
           * data-grid.module.spec.ts
