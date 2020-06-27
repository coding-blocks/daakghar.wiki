
### Global Macros 

Global macros are basically variables that we can put in place of variables on any kind of template. For example some data is common to entire coding blocks

- `cb_org_name` : "Coding Blocks Pvt. Ltd"
- `cb_addr` : "47, Nishant Kunj, Pitampura, New Delhi" 
- `cb_pan_no`: "xxxxx"

We must have functionality to 

- See all global macros
- Add/Remove/Edit them

### Template Management

We must have the ability of the following 

- Create/Edit/Preview Templates 
- Preview Templates with injected variables
- Whenever a template is created all the `{{var}}` type variables should be extracted out and shown in a table 
- Import/Export of templates
- HTML templates will support inline CSS and image embeds (no external CSS files)

#### Example: 

This is an example SMS Template
```hbs
Welcome {{user}} to {{app}}. Thanks for signing up
```

There should be this table in the preview editor

| variable | value                    |
|----------|--------------------------|
| app      | **Online Coding Blocks** |
| user     | **Arnav Gupta**          |

And final rendered preview, for eg. 

```hbs
Welcome Online Coding Blocks to Arnav Gupta. Thanks for signing up
```


### Communication API 

This API allows other Coding Blocks Apps to send messages via all these mediums, by calling DaakGhar. 

In the simplest form, communication API will look like this 

**POST** `/send/{medium}` 

BODY
```javascript
{
	"transport": "...",  // sendgrid, or SES etc
	"template_id": "xxxx",		// client should know which template to be using. must have been created previously
 	"recipients": [ 123, 436, 468 ]  // array of oneauth ids
	"variables": {
		"event": "Online Coding Blocks Workshop",
		"name": "{{recipient.fullname}}"
	}
}
```