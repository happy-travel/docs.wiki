Create a personal token as it described at [Create GitHub Token for Nuget Packages Usage](https://github.com/happy-travel/docs/wiki/How-To-%5C-Create-GitHub-Token-for-Nuget-Packages).

Add your token to NPM user config: 
```ps
npm config set //npm.pkg.github.com/:_authToken b41683932d2c1945fb5d6a1d96824ea0f7d68a9a
```

Create or update .npmrc file next to your package.json and place the following string: `registry=https://npm.pkg.github.com/happy-travel`.

Add dependency to your project and use `npm install`.