#### How do I configure a REST-ful API like Github?

In my repo, I will run 
          `npm install restangular` or 
          `bower install restangular` or 
          in my index.thml adding to the scripts 
```                            <scripttype="text/javascript"src="http://cdnjs.cloudflare.com/ajax/libs/restangular/1.3.1/restangular.js"></script>
<script type="text/javascript"                src="http://cdnjs.cloudflare.com/ajax/libs/restangular/1.3.1/restangular.min.js"></script>
```
#### How would I request a list of...
If they are like that `class org/repos/issue`

### ...Repos for the class Org?

`Restangular.all("class Org")`

### ...Issues for the class Repo?

`Restangular.one("class Repo", issues)`

### ...Issues for a specific Milestone?

`Restangular.one("milestone", issues)`