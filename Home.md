Welcome to the shinytutorials wiki!

I've created this space for all documentation on building the site.

## Tutorial Drafting

### YAML Snippet in vs code

You can either copy the yaml structure from the README or you can create a new snippet in vscode (or your preferred text editor. If using vscode, open the command palette and type `snippets`. Select "Preferences: Configure User Snippets". Then, type markdown and select `markdown.json`. In the file, copy the following lines after the comment or any other snippets.

```
"Blog Post YAML": {
	"prefix": "blog",
	"body": [
		"---",
		"title: \"\"",
		"subtitle: \"\"",
		"abstract: \"\"",
		"date: \"$CURRENT_YEAR-$CURRENT_MONTH-$CURRENT_DATE\"",
		"updated: \"$CURRENT_YEAR-$CURRENT_MONTH-$CURRENT_DATE\"",
		"keywords: [\"\"]",
		"---"
	],
	"description": "YAML template for blog posts"
}
```

Save and switch to the markdown file. To use the snippet type `blog` and then hit `ctrl` + `space`. 