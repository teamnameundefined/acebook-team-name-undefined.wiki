# Personal learning documentation

Please document your learnings here. 

## Ibrahim

## Dan

## James

## Thomas

## Nikhil

**Quick notes**

#### Error loading `sqlite3`

Trying to launch a vanilla rails install, kept getting the `replace_gem: Error loading the 'sqlite3' Active Record adapter` error. Found [this](https://stackoverflow.com/questions/54529739/replace-gem-error-loading-the-sqlite3-active-record-adapter-while-creating) link that helped solved it. The solution was to explicitly specify the Gem (`gem 'sqlite3', '~> 1.3.6'`) and do a `bundle update` (which I didn't know was a thing)