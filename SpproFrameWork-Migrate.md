Connect to SharePoint 

![](https://s10.postimg.org/50288n6qh/screen.png)

Choose SharePoint Lists & fields to create .cs Entity 

![](https://s3.postimg.org/w0d3qo9v7/screen2.png)

Choose Namespace, Context Class Name and Project Location (.cs files are created)

![](https://s22.postimg.org/nezht89o1/screen3.png)

Save your SP Entity Project so you can update the Model should you add/update any lists

![](https://s4.postimg.org/dhj3uzmh9/screen4.png)

Include the files into your projects.

![](https://s10.postimg.org/ge4nxvtmx/screen45_PNG.png)

Start accessing your lists via Strongly Typed C#
`  SecureString password = FetchPasswordFromConsole(); //Create Secure String Password`
        `try`
          `{`
            `using (var context = new ClientContext(webSPOUrl))  //Create Client Context using Shaerpoint URL`
            `{`
                `context.Credentials = new SharePointOnlineCredentials(userName, password);  //Use Credentials`
                `SpContext SpoContext = new SpContext(context); //Sp Context. Class Named via the SpproFramework GUI`
                `var property = SpContext.Properties.Query("Id=3")[0];  //Get First entity with ID = 3, Any field can be used to query`
                `property.Description = "My House"; //Update the Entity Property`
                `SpContext.UpdateOrCreate(property); //Save Change back to SharePoint`
            `}   `
        `}`
