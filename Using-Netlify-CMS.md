# 1. Accessing the Admin Panel
## A. Production Environment
1. Visit acm.mcl-ccis.net/admin
2. Login using your GitHub account (You might have to send your email address to Job before you can login)
3. Done! You can now manage the content of the website.

## B. Development Environment
1. Open the project folder in VS Code or console/terminal (`cd <PATH to project folder>`)
2. Run `gatsby develop`
3. Open another terminal/console and run `npx netlify-cms-proxy-server` and install if needed
4. Visit http://localhost:8000/admin
5. Done! You can now manage the content of the website.

For more information about using Netlify CMS in a local git repository, see [this documentation](https://www.netlifycms.org/docs/beta-features/#working-with-a-local-git-repository)

For more information about modifying the 'Schema' of the CMS, see [this documentation](https://www.netlifycms.org/docs/configuration-options/)

# 2. Getting content from the CMS
1. Go to http://localhost:8000/___graphql
2. Create and Test your Query
3. Copy your query
4. Export a constant named query with the value of the query. See the code below
```js
// --- Page.js ---
import * as React from "react"

// Make sure that your query name is unique
export const query = graphql`
    query GetEvents{
        event{
            title
        }
    }
`

export default function Page({data}){
    // we can now use the data from, the query like this
    return <div>{data.event.title}</div>
}
```
For more information, see [the documentation](https://www.gatsbyjs.com/docs/how-to/querying-data/page-query/)