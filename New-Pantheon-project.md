Create a new Site on Pantheon with Drupal 7 installed. Create a Multidev Environment and give the branch a descriptive name.

In the Sites version of the site you're working on, make sure all the changes you want are pushed.

In the Projects version of the site you're working on, pull changes to the branch you want to push to Pantheon.

In the Projects version of the site you're working on, modify scripts/build.sh to add the SITENAME and the GITREPO. The GITREPO will look something like `ssh://codeserver.dev.[LOTS OF STUFF]/~/repository.git`. You can find it by clicking the Git button on the Code page of your Pantheon Dev Site page.

Type:  
`./scripts/deploy.sh -b [NAME OF ENVIRONMENT YOU JUST MADE ON PANTHEON]` (example: base.relief-international.pantheon.io)