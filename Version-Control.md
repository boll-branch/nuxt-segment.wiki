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

Now that you have your new version of the `nuxt-segment` app and it has a version tag applied to it you can create a new branch in the `nacelle-boll-branch` repo that references this version.

There's two ways you can get NPM to install the new version.

## NPM Install (Preferred Method)
1. From the terminal just run `npm install https://github.com/boll-branch/nuxt-segment.git#vX.X.X` replacing `X.X.X` with your new version.
1. This will force npm to run the install and look for that specific version through the commit hash version.
1. Once installed, confirm you see the `package.json` and `package.lock` file as uncommitted files. Make sure you commit both and npm can be very lazy and when you don't have an updated lock file, Vercel never seems to pull the latest version.

## Package.json Change
1. Head to `package.json` and manually change the `"@dansmaculotte/nuxt-segment": "https://github.com/boll-branch/nuxt-segment.git#vX.X.X"` to reference the new version.
1. Once change you can run `npm install` or `npm i` as normal.
1. Like before, confirm you have a new package.json file.
1. Sometimes this again might not update, and in those instances using the preferred method above seems to force npm to update the lock file more consistently. 

# Developing Locally

If you are making some small changes, you can just run your code changes and push to master with a patch tag and then run `npm install` locally to pull those changes.

When making a lot of changes or some more complex and you don't want to be constantly pushing to master with tags - then you can use `npm link`.

The command for this package would be:

`npm link @dansmaculotte/nuxt-segment`

This will create a symlink to your npm package which you can reference globally. 

## Removing the link
When you no longer want the link to work you need to un `npm rm --global foo` and replace `foo` with the name of the package. You need to remember the `--global` flag as the symlink is created as a global module when you first run `link`
 