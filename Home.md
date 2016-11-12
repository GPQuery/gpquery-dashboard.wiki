Welcome to the gpquery-dashboard wiki!

## Style Guides ##

### AngularJS

GPQuery uses Angular 1.4 with plain Javascript.  

A move towards component-based architecture, version 1.5, and ES6 will be planned for the near future.

Make sure your IDE or text editor loads the `.editorconfig` file, which will take care of coding style.

GPQuery adheres partially to johnpapa's Angular 1 style guide, found [here](https://github.com/johnpapa/angular-styleguide/tree/master/a1).  A few deviances are as follows:

* You'll notice the `indent_size` is set to `2` in `.editorconfig`, unlike the `4` space indentation shown in the style guide; `indent_type` is set to `space`
* It is highly unlike you'll need to manually `$inject` dependencies; the Gulp task automation takes care of Angular dependency injection
* File and component naming conventions as follows:
  * Controller `foo.controller.js`: `.controller('FooController', FooController);`
  * Directive `fooBar.directive.js`: `.directive('fooBar', 'fooBarDirective);`
  * Factory/Service: `foo.service.js`: `.factory('Foo', fooFactory);`
* __When in doubt, check existing, complete code!__

__Note__: as of writing this (Saturday, November 12, 2016 at approximately 16:30 EST) there exist some inconsistencies within the codebase.




* * *




## Git Flow ##

### 1. New Branch ###

Before you do anything, make sure you're on `develop` and you're up to date:

```
git checkout develop
git pull origin develop
```

When you want to begin working on a ticket (issue), check out a new branch with the issue number and an abbreviated title.

```
git checkout -B feat/123-abbrev-issue-title
```

Let's use [Ergast Data Service · Issue #4](https://github.com/GPQuery/gpquery-dashboard/issues/4) as an example:

```
git checkout -B feat/4-ergast-service
```

Just make sure the branch name is *specific* enough to be recognisable, but *not too long*.


### 2. Commit Changes ###

Simply:
 * Commit often
 * Write good messages
 * Don't commit unfinished work
 * Test the changes before making commits

Continuing our example:

```
git commit -a -m "Create Ergast data service"
```

### 3. Pushing Branches ###

Unusual circumstances aside, push feature branches *only when ready for PRs*.

### 4. Pull Request ###

Create a pull request via GitHub.  

Always set `develop` as base, and make sure there aren't any conflicts.

### 5. Merging ###

Currently only the repository administrator can approve pull requests.  

Upon approval, the feature branch will be merged into `develop` and deleted from the repository.

## Git Flow Summary ##

```
# Make sure `develop` is up to date
git checkout develop
git pull origin develop

# Create new feature branch
git checkout -B feat/9-issue-name

# Make changes to `README.md` and commit
git add README.md
git commit -m 'Update `README.md`'
# Delete some files and commit
git add .
git commit -m 'Remove `LICENSE.md` and `DATABASE.md`'

# After completing the issue, push:
git push -u origin feat/9-issue-name

# Now the rest is handled on the GitHub site
```

---

Fin.