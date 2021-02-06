Welcome to the shinytutorials wiki!

## Getting ready to deploy

Before you push to the GitHub repository, make you have done the following.

- Make sure you are working on the `dev` branch or a new one
- Make sure all YAML headings are updated. When creating a new markdown file, make sure `date` and `updated` are the same. Change the `updated` field when the content of the post has changed.
- A table of contents is required. Make sure items are clickable.
- The tag `<!-- endexcerpt -->` is vital and must be included. This tag is used to separate the table of contents and the body of the post, and then used to generate the sidebar layout. This should not be removed!
- Run `yarn clean` or `npm run clean`

