(TODO: Insert lecture here about how if something can be done with just CSS it should be.  Don't make components for things that are just a tag and a class.)

Related issue: https://github.com/vugu/vugu/issues/146

## Built-in HTML element wrappers ([vgform](https://github.com/vugu/vugu/tree/master/vgform)):
- input 
  - text and variations like email, number, etc.
  - checkbox
  - radio
- select
- textarea

There are more, such as file upload inputs, but the above covers the majority of common forms.

## Dynamic Components (cannot be implemented with just CSS):
- tooltip
- data table
  - fast to get started ("just dump out this slice of structs")
  - slots to override individual rows, fields, etc.
  - paging, server-side or client-side
  - column sorting
  - detail row expansion (click to show details)
  - integration with paginator (but it's a separate thing)
- paginator
- modal/dialog
- nav bar fold-out
- tabs
- carousel
- popover (possibly this is just a simple click event behavior, in which case don't make a component, just the click function)
- snackbar/overall notification
- menus/drop-downs (some functionality can be CSS-only and this should be tried first but possibly needs custom events)
- form validation
  - review current HTML form validation functionality carefully to determine what else we need on top of it (if anything)
- tag input (e.g. with chips)
- auto-complete text
- scrollspy (bootstrap)
- rich text editor (would be nice, not vital initially)
- code editor (probably will end up making one for the playground, making reusable would be better)

NOTE: We'll need some practical experience with mobile to determine how to best handle the variations needed for that.

## CSS Library Candidates:

- https://getbootstrap.com/
- https://getmdl.io/
- https://mildrenben.github.io/surface/
- https://bulma.io/
- https://materializecss.com/
