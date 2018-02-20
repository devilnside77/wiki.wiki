Lien de référence :

[Yarn all the things](https://medium.com/@empirecoder/Yarn-all-the-things-67a5b9839152)

# Explication

Yarn est un gestionnaire de package similaire à [[Npm]] avec des performances amélioré et une compatibilité avec celui-ci. Il est ainsi possible de switcher de [[Npm]] a [[Yarn]] dans le même projet.

# Configuration

## Installing

```BASH
npm install -g yarn
yarn --version
yarn --help
yarn # default command is 'install'
```


## Uninstalling


```BASH
yarn cache clean
npm uninstall -g yarn
```

## Switching a project from [[Npm]] to Yarn

```BASH
cd my-repo
rm -rf node_modules
yarn install
```

If present, delete [[npm-shrinkwrap.json]] from the file system and remove it from source control.

## Roll back a project from Yarn to [[Npm]]

```BASH
cd my-repo
rm -rf node_nodules
npm install
```

# Features

## Same as [[Npm]]

### Package.json file
[[Yarn]] uses the same package.json file at the root of your project’s working directory. It also saves dependencies to the same [[node_modules]] folder. You can easily switch a project from [[Npm]] to [[Yarn]] or back. I will describe steps for this further into the post.

### [[Npm]] registry
It’s important to note that both these command line tools still make use of the same [[Npm]] registry. Which consists of an ecosystem of Node.js modules, that you can load into your application package.

### [[Npm]] scripts
Good news. [[Yarn]] can also run the same [[Npm]] scripts, that you define in package.json.
[[Bower]] registry
[[Yarn]] can also act as a replacement for the [[Bower]] command line utility, to get access to the [[Bower]] registry. So, it can manage both Bower_components and [[node_modules]] folders within the same repo, but I will focus on [[node_modules]] for this post.

[[Npm]] is a better package manager than [[Bower]], because there is no concept of a Lockfile or Shrinkwrap file for [[Bower]]. Last time I checked, there was no plan to add that feature. IMO, [[Npm]] or [[Yarn]] can do everything [[Bower]] can do, but better. This topic would be a separate post.

## New

Most [[Npm]] commands are still available in [[Yarn]], but there are some new useful commands too. Here is a good post to get yourself up to speed: [[Npm]] vs [[Yarn]] Cheat Sheet. Or read some [[Yarn]] documentation for Migrating from [[Npm]]. Or you can read my summary below.

### Some cool new CLI commands

* `yarn licenses ls`  — Allows you to list licenses for installed packages.
* `yarn licenses generate-disclaimer` — Generate sorted list of licenses from all the installed packages.
* `yarn pack`— Creates a compressed gzip archive of package dependencies.
* `yarn self-update` — Updates [[Yarn]] to the latest version.
* `yarn why` — Show information about why a package is installed.

### Yarn threads are speedy

[[Yarn]] parallelizes (threads) operations to maximize resource usage so install times are faster. [[Npm]] installs packages in sequence. Meaning it will wait until a package’s installation is complete, before moving onto the next pending package.

### Checksum security

[[Yarn]] uses checksums to verify the integrity of every installed package before the contained code runs. This is more secure than what [[Npm]] currently offers.

Furthermore, the [[Yarn]] installation itself can include verifying a GPG signature, but only for the alternative curl installation script.

### Consistent installations

Using a concise Lockfile format and a deterministic algorithm for installs, [[Yarn]] is able to guarantee that an installation that worked on one system, will work exactly the same way on any other system, regardless of install order. Awesome sauce.

The [[Yarn]] install command will lay out your [[node_modules]] folder using [[Yarn]]’s resolution algorithm that is compatible with the Node.js module resolution algorithm.

### Network performance

[[Yarn]] queues up requests and avoids request waterfalls to maximize network usage.
Network resilience
A single package request failing won’t cause an entire install to fail. Upon failure, [[Yarn]] will attempt to install the dependency again, before continuing.

### Offline mirrors

Create an offline backup of your package’s dependencies, as a zipped tarball. Which you can store and share, using source control or a file system. For more, see the Running [[Yarn]] offline blog post.

## Different 

One main difference between the two clients is that [[Yarn]] uses a Lockfile [[Yarn.lock]] (on by default) to track the installed dependencies and [[Npm]] can use a Shrinkwrap [[npm-shrinkwrap.json]] file (off by default) to do the same thing. [[Yarn]] does not support the [[Npm]] Shrinkwrap file. The purpose of these two files is to track and lock down the versions of the installed dependencies. So those other developers, on different machines, are able to reproduce the same development environment.

After a dependency change the [[Yarn.lock]] file is updated with the exact package version number of each dependency (including sub-dependencies) installed in the [[node_modules]] folder. You should check the [[Yarn.lock]] file into the project’s source control. To share with other developers and maintain package version consistency.

In contrast to the [[Npm]], [[Yarn]] doesn’t care about either its dependencies’ [[npm-shrinkwrap.json]] or [[Yarn.lock]]. [[Yarn]] only uses the root working directory Lockfile. This may confuse some users. For a deeper explanation on why this was by design, see this post: Lockfiles should be committed on all projects. As the title states, they recommend committing your projects Lockfile into source control. Regardless of the type of project that your package is. Be it a full application (e.g. your-site.com) or a reusable shared library (e.g. Bootstrap).

If you choose not to include a Lockfile or Skrinkwrap within your source controlled project, then each team member can choose which package manager to use with package.json.