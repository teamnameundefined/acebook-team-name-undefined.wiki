# Personal learning documentation

Please document your learnings here. 

## Ibrahim

## Dan

## James

## Thomas

## Nikhil

**Quick notes**

#### Error loading `sqlite3`

1. Trying to launch a vanilla rails install, kept getting the `replace_gem: Error loading the 'sqlite3' Active Record adapter` error. Found [this](https://stackoverflow.com/questions/54529739/replace-gem-error-loading-the-sqlite3-active-record-adapter-while-creating) link that helped solved it. The solution was to explicitly specify the Gem (`gem 'sqlite3', '~> 1.3.6'`) and do a `bundle update` (which I didn't know was a thing).

2. Creating issues on your repo automatically makes tickets out of them you can use in your gitHub project. Referring to your issues in your PRs can also mark them as `solved` but need to research the keywords that need to be be used. 