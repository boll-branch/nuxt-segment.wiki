As the Nuxt Segment package is a fork of the `dansmaculotte/nuxt-segment` we've not got it properly set up to NPM to have their source control (something to do later down the line for sure) but we can use versioning through tags to achieve the same affect.

There's two main steps for the version control by using the GIT specific commit hash as the NPM package location.

# Versioning on the Nuxt plugin

1. When you are ready with your code changes you can commit you work as normal with your usual commit message etc.
1. Once you have commited you work, if you are on a separate branch like a feature. Then merge those changes back into master.
1. From master you need to run `npm version` and then the version update you wish to make.
  * `npm version patch` - updates the patch version i.e the last digit `X.X.1` to `X.X.2`
  * `npm version minor` - updates to the next minor version i.e the middle digit `X.1.X` to `X.2.X` 
  * `npm version major` - updates to the next major version i.e the first digit `1.X.X` to `2.X.X`
4. Once you have run this command in the console, npm will automatically create a new commit for you with the new version and most importantly tag that commit with the version number.
5. Now you need to push your branch to master but you need to make sure you push tags with it. If you use the terminal you can use:
  * `git push origin <tag_name>` to push the specific tag along with the commit.
6. Now you can go to the master branch in the GIT repo and filter by that tag you've just pushed. You should see it like so:

![image](https://user-images.githubusercontent.com/32519106/163942209-c26d63c9-f707-476d-aa3e-14805b666ad2.png)

# Versioning on the Nacelle site repo